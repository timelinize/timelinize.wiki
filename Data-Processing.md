Data imports are processed like a [pipeline involving 3 phases](https://github.com/timelinize/timelinize/blob/8d48eecdf142330fc8f9c239130a787eaccc0a15/timeline/pipeline.go#L24).

The data source is given a channel on which to send **graphs**. Graphs are data structures that contain items or entities, relationships, or even checkpoints (to make imports resumable).

The processor reads graphs from the channel into a batch, up to an approximate max batch size. (It's approximate because each graph is a root node, which may have an arbitrary number of other graphs connected to it.) Then, the batch is submitted for processing down the pipeline. Batching in this way increases parallelism during part of the pipeline and reduces DB transactions in another, both optimizing for fast imports.

The 3 phases of the pipeline are:

# Phase 0

A simple validation/sanitization phase. For example, sometimes timestamps come in that are out of the range for serializable JSON, causing errors later in the UI. It can also mark items for skipping, like if the timestamp is outside the configured timeframe for the import.

# Phase 1

The first "real" step is to download the data. The term "download" is used loosely here; it might just be reading a variable with some text/bytes, or it could be copying a file from disk, or, indeed it might be downloading over a network.

In any case, phase 1 reads up to a buffer size of the data, then uses that buffer to determine the media type (formerly "MIME type") if not already provided, and whether to store the file in the `items` table in the DB or in a file on disk. The data will be stored in the `items` table only if it's a text media type and it's small enough to fit comfortably in the table (for performance reasons). If it's large text, or if it's binary data, it goes on disk.

If it goes in the DB, the text is attached to the item for the next phase. If it goes on disk, a file is allocated in the repository and the buffer we filled is flushed to that file, followed by any remainder of the stream. The file is placed in a folder based on data source and date, and the file is named using the information available with the item. The item's filename is preferred, but if it doesn't have one or isn't known, we generate a filename based on timestamp, or just random characters if we have to.

These file downloads happen concurrently thanks to not needing any sort of locks: we simply rely on the file system's atomic O_EXCL flag to only create a file if it does not already exist.

# Phase 2

Now that all the item data has been downloaded for the batch, in phase 2 we open a DB transaction to store the items and entities.

For items, we first check the `items` table to see if a row representing the item already exists. The unique constraints are used to determine which fields to select on. If a row is found, a number of logical steps are applied to determine what, if anything, to update, and how to handle an associated data file (i.e. replacing, renaming, adding, or deleting one).

Then the item row is populated with the new data according to the update policies (if updating), and then inserted/updated in the DB.

Because the unique constraints and update policies can be over disjoint fields, it is theoretically possible for a "duplicate" row to exist at the end of this operation, depending on how you define a duplicate. However, this is very rare, and has not really been encountered in the wild yet. Loading a row representing an existing item and detecting duplicate rows are logically different operations, so we may implement a function later that can clean up duplicate item rows using custom methodology.

For entities, they are looked up by their identifying attributes, and then updated/inserted into the DB.