04 · IndexedDB: Events, Timestamps, Snapshot Blobs, Settings

Status: research only, code not run · Labels: Sourced / Design choice / Verify

1. What IndexedDB is (Sourced)
A low-level browser API for storing significant amounts of structured data, including files and Blobs. It supports indexes for fast lookup, is transactional, and is asynchronous (operations fire events on IDBRequest objects).
Any object supported by the structured clone algorithm can be stored.
It follows the same-origin policy, so data is not shared across origins.
It is available inside Web Workers.

Source: MDN: IndexedDB API.

Key objects: IDBFactory (indexedDB.open), IDBDatabase (a connection), IDBTransaction (scope plus readonly/readwrite), IDBObjectStore, IDBIndex, IDBCursor, IDBKeyRange, and IDBVersionChangeEvent.

Course connection: your slide 8 describes IndexedDB as a structured database in the browser (object stores, primary key, index on createdAt, transactions, objects + blobs), and warns that "refresh survives" does not mean "permanent backup".

2. Proposed schema (Design choice)

Database name: motionguard · Version: 1

Object store	Key	Value (example fields)	Indexes
events	id (auto-increment)	{ id, ts, durationMs, motionRatio, boxCount, maxBox: {x,y,w,h}, hasSnapshot, note }	by_ts on ts
snapshots	eventId (same as the event's id)	{ eventId, blob, mime, w, h, bytes }	none
settings	key	{ key: 'config', threshold, blur, minArea, cooldownMs, saveSnapshots, retentionMax, schema: 1 }	none

Why this shape:

Keep Blobs out of the events store. Listing the log then reads only small metadata records, not megabytes of images. Load a snapshot only when the user clicks an event.
Timestamps: store ts as a number of epoch milliseconds (Date.now()). It sorts correctly, is timezone-independent, and is easy to index. Format it for humans only at display time.
Settings as one record keyed 'config' is simple. Include a schema field so you can migrate settings later.
Metadata only, no raw frames. Never store video. Snapshots are optional and off by default (see 07).
3. Versioning (Sourced)

The W3C IndexedDB spec shows the standard migration pattern. You call indexedDB.open(name, version). If the stored version is lower (or the database is new), upgradeneeded fires. Inside it you create object stores and indexes, branching on event.oldVersion so each upgrade step runs only once. In an upgrade handler you can reach the upgrade transaction through request.transaction to add an index to an existing store.

Sources: W3C Indexed Database API 3.0, MDN: IndexedDB API.

The spec also explains that a client that wants to upgrade cannot do so until all other connections to the older version close. To avoid blocking, existing connections should listen for versionchange and close (or reload).

js
// ILLUSTRATIVE, UNTESTED. Pattern adapted from the spec's structure
function openDb() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open('motionguard', 1);

    req.onupgradeneeded = (e) => {
      const db = req.result;
      if (e.oldVersion < 1) {
        const events = db.createObjectStore('events', { keyPath: 'id', autoIncrement: true });
        events.createIndex('by_ts', 'ts');
        db.createObjectStore('snapshots', { keyPath: 'eventId' });
        db.createObjectStore('settings', { keyPath: 'key' });
      }
      // Future: if (e.oldVersion < 2) { ... add a new index/store here ... }
    };

    req.onsuccess = () => {
      const db = req.result;
      db.onversionchange = () => { db.close(); /* tell user to reload */ };
      resolve(db);
    };
    req.onerror   = () => reject(req.error);
    req.onblocked = () => reject(new Error('DB upgrade blocked by another tab'));
  });
}

Rules of thumb (Design choice / general knowledge):

Never change the schema without increasing the version number.
Only create or delete stores and indexes inside onupgradeneeded.
Opening with a lower version than the one already stored fails with a VersionError. This is a common cause of "it worked yesterday" during development. Fix by deleting the database in DevTools (see 06) or by using the correct version.
4. Transactions (Sourced + Design)

Sourced. You open a transaction with db.transaction(storeNames, 'readonly' | 'readwrite'). The spec's examples show that when all requests succeed the transaction commits, that a failed request (for example, violating a unique index) causes the transaction to abort unless you call event.preventDefault(), and that you can observe this via tx.onabort / tx.error. A readwrite transaction can span several stores, so writes to several stores can succeed or fail together. Source: W3C Indexed Database API 3.0.

MotionGuard application: saving an event with its snapshot should be one readwrite transaction over ['events','snapshots']. Either both records exist or neither does, with no orphaned snapshot.

js
// ILLUSTRATIVE, UNTESTED
function saveEvent(db, meta, blobOrNull) {
  return new Promise((resolve, reject) => {
    const tx = db.transaction(['events', 'snapshots'], 'readwrite');
    const evStore = tx.objectStore('events');
    const putReq = evStore.add({ ...meta, hasSnapshot: !!blobOrNull });

    putReq.onsuccess = () => {
      if (blobOrNull) {
        tx.objectStore('snapshots').put({
          eventId: putReq.result,        // auto-generated key
          blob: blobOrNull,
          mime: blobOrNull.type,
          bytes: blobOrNull.size
        });
      }
    };

    tx.oncomplete = () => resolve(putReq.result);      // committed
    tx.onabort    = () => reject(tx.error);
    tx.onerror    = () => { /* request error; tx will abort unless prevented */ };
  });
}

Design choices and cautions (general IndexedDB knowledge, not fetched this session; verify in MDN's Using IndexedDB and IDBTransaction pages):

A transaction auto-commits when it has no pending requests. Do not await unrelated async work (like fetch or a timer) in the middle of a transaction; it may close before your next request and you will get a TransactionInactiveError. Create the Blob before opening the transaction.
Treat tx.oncomplete (not the individual request onsuccess) as the signal that data is durably committed.
Wrap the callbacks in a small promise helper (as above) so the rest of the app can use await.
5. Storing a snapshot Blob

Sourced: IndexedDB can store files and Blobs (MDN IndexedDB page above).

Design choice / general knowledge (Verify):

Produce the Blob from the canvas with canvas.toBlob(callback, 'image/jpeg', 0.7). JPEG at moderate quality is far smaller than PNG for camera frames. I did not fetch the toBlob docs in this session; check MDN before citing.
Downscale the snapshot (for example, 320×240) and consider drawing the bounding box on it.
To display a stored snapshot, use URL.createObjectURL(blob) and call URL.revokeObjectURL(url) when done so the URL does not leak.
Cap storage: keep at most N events (for example, 200–500). After each insert, delete the oldest beyond the cap (iterate the by_ts index with a cursor, or delete by key range).
6. Persistence after refresh (Sourced)
IndexedDB data is written to the browser's storage for that origin and survives page reloads and browser restarts (that is the point of the API). This is what makes "refresh the page and the log is still there" work, and your settings (sliders) can be reloaded the same way at startup.
But storage is best-effort by default. MDN explains that best-effort data persists as long as the origin is below its quota, the device has enough free space, and the user does not clear it. The browser may evict best-effort data under storage pressure without asking. web.dev says the same.
An app can ask for persistent storage with navigator.storage.persist() (which resolves to a boolean). Check the current state with navigator.storage.persisted() and inspect usage with navigator.storage.estimate(). Persistent buckets are cleared only after best-effort ones, and persisting may require a user permission depending on the browser.
Quotas apply per origin. MDN's quota page gives browser-specific limits; for example, for Chromium-based browsers an origin can store up to 60% of the total disk in both modes, and Firefox's best-effort limit is smaller.
Handle QuotaExceededError (web.dev shows catching error.name === 'QuotaExceededError').

Sources:

MDN: Storage quotas and eviction criteria
MDN: Storage API
web.dev: Storage for the web
web.dev: Persistent storage

Design choices / Verify:

Call persist() only in response to a user action (for example, a "Keep my log safe" toggle). Tell the user what it does. If it returns false, say that the browser may clear the log.
Provide Export (download events as JSON or CSV) and Delete all buttons. This is also what your course slide means by "export it": refresh survival is not a backup.
Private or incognito windows typically discard data when closed. Mention this in the UI. I did not retrieve a source, so verify in the browsers you demo.
Test persistence: record an event, hard-reload, close and reopen the tab, and confirm the log and settings return.
7. Inspecting with Chrome DevTools (Sourced)

Application panel → IndexedDB. You can see databases (with origin and version), object stores, key/value pairs, indexes (click one to sort by it), "Total entries," and "Key generator value." Values do not update in real time (click Refresh). Keys and values are not editable in the panel, but you can run code in DevTools Snippets to edit data. You can delete one key-value pair, clear an object store, delete a database, or use the Clear storage pane (with the IndexedDB box checked) to clear all site data. Source: Chrome DevTools: View and change IndexedDB data

More troubleshooting steps are in 06.

8. Sources for this document
https://developer.mozilla.org/docs/IndexedDB
https://www.w3.org/TR/IndexedDB/
https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
https://developer.mozilla.org/docs/Web/API/Storage_API
https://web.dev/articles/storage-for-the-web
https://web.dev/articles/persistent-storage
https://developer.chrome.com/docs/devtools/storage/indexeddb
