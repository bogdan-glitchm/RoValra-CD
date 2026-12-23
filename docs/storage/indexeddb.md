---
title: IndexedDB
status: new
comments: true
tags:
    - Storage
---

You shouldn't use IndexedDB directly, as that remains editable by the webpage (Roblox) and other extensions, and is not erased on extension uninstall (as it's bound to the webpage origin and not the extension).

Instead, RoValra provides an IndexedDB handler that executes instructions in the background script.

While Chrome local storage is good for settings or small amounts of data, IndexedDB is better for large quantities of data as it has practically no size limit.

## Usage

=== "`JavaScript`"

    ```js linenums="1"
    import * as indexedDb from '../../core/storage/indexedDb.js';

    const STORE = 'yourFeatureName';

    // Returns the value, or null if nothing is stored
    const data = await indexedDb.get(STORE, userId);

    // Values can be any object, keys are always converted to strings
    await indexedDb.set(STORE, userId, { items: [], lastUpdated: Date.now() });

    await indexedDb.remove(STORE, userId);

    // Deletes everything in the store
    await indexedDb.clearStore(STORE);

    // Called in every tab whenever a key in the store is set or removed.
    // key is null when the whole store was cleared. Returns a function to stop listening.
    const unsubscribe = indexedDb.onChanged(STORE, (key) => {
        // re-read and update your UI
    });
    ```

=== "`TypeScript`"

    ```ts linenums="1"
    import * as indexedDb from '../../core/storage/indexedDb.js';

    const STORE: string = 'yourFeatureName';

    // Returns the value, or null if nothing is stored
    const data: unknown = await indexedDb.get(STORE, userId);

    // Values can be any object, keys are always converted to strings
    await indexedDb.set(STORE, userId, { items: [], lastUpdated: Date.now() });

    await indexedDb.remove(STORE, userId);

    // Deletes everything in the store
    await indexedDb.clearStore(STORE);

    // Called in every tab whenever a key in the store is set or removed.
    // key is null when the whole store was cleared. Returns a function to stop listening.
    const unsubscribe: () => void = indexedDb.onChanged(STORE, (key) => {
        // re-read and update your UI
    });
    ```
