Data imports are processed like a [pipeline involving 3 phases](https://github.com/timelinize/timelinize/blob/e296b73d2da58124a1a9e3dc9759b3f5da9d8ede/timeline/processing.go#L125).

The data source is given a channel on which to send **graphs**. Graphs are data structures that contain items or entities, relationships, or checkpoints to make imports resumable.

The processor spins up a number of worker goroutines (currently just 1, since the bottleneck is the DB) that read from this channel and fill up the shared **batch** up to a certain size (number of items). The batching helps reduce the number of DB transactions. Once the batch is full, the goroutine that filled it starts the pipeline on the batch. This processing occupies the goroutine while the other workers continue to fill up the next batches and run their own pipelines.

The 3 phases of the pipeline are:

## Phase 1

This phase inserts the items into the database and prepares data files for writing. It opens an exclusive DB transaction where the following occurs.

The item is inspected to determine whether its contents will be stored in the DB or as a data file. This depends on its length and content-type. We try to infer any missing information we need; e.g. the content-type is sniffed if it is not provided by the data source, and we can also choose an item classification in some cases.

We then try to find if the item is already in the database. This depends on "unique constraints" (not the DB concept, but a user configuration of what constitutes an identical item). For example, if the item has an ID assigned by the data source (an "original ID") then that is simply used paired with the data source, as a unique key. If not (which is most often the case), the rest of the item's properties are used: text data (if non-binary and small enough), timestamp, location, etc. Sometimes we don't know if we have the item yet, like if we have to stream a large file. Timelinize does NOT download large files into memory; it streams directly to disk.

If the item is found, there's a number of logical checks to decide if we should reprocess the item. Maybe it's getting updated. Maybe the data file on disk got corrupted (requires integrity checking to be enabled).... there's a lot of conditions, you can look in the code for it.

If we do end up deciding to write a data file (content is binary, or large text) then we first rename any existing file to a temporary backup, then create a new file in the repo to write to. We choose a path based on the timestamp of the item (`year/month/data_source`) but we also guarantee uniqueness in its folder and across case-insensitive file systems so the timeline remains portable.

Once we have the filename (if applicable), we then write the item to the database (or update it). This is a very flexible process, as the user can customize what gets updated and under what conditions.

Entities and relationships are also inserted (or updated).

Note that we have not actually stored the item content yet unless it is a small text item.

## Phase 2

The batch then proceeds to phase 2, where any data files are downloaded. This phase receives a handle for each output file created in phase 1 and performs the I/O work to download or write the data into the file. While streaming, the file hash is being computed. No database transactions happen in this phase. This frees up the database to remain available while potentially slow downloads occur.

## Phase 3

In phase 3, we obtain a lock on the database and go over the batch again; this time we have the complete item with its data file, so we can now check for duplicates one more time. We query the database for any other item that has the same content hash, and if another one exists, we carefully clean up the duplicate we just created.

We also remove the new item if the file we wrote to is empty.

Finally, data files are also de-duplicated, so if the same file is already being used by another item, we delete the newly-downloaded file and instead point the new item to the existing data file. (This means that data files can be referenced by more than 1 item. It can save a significant amount of disk space.)