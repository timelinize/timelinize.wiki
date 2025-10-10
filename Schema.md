Timelinize repositories consist of a folder with a SQLite database (acting as both an index and a data store) and data files (for non-text and large text data). The database is the ultimate source of truth in a repository. Its schema has been designed in a way to make it as flexible and simple as possible for storing and indexing a wide variety of data from various sources, and to make the management of such data reliable.

The schema file is at [timeline/schema.sql](https://github.com/timelinize/timelinize/blob/main/timeline/schema.sql). It gets embedded into the application binary. I have gone to lengths to document it inline with comments, so be sure to give them consideration as well.

**:warning: This application is still being actively developed and the schema is changing often. Schema changes are often not compatible with old versions of the program. Please be aware of this and start with a clean slate when upgrading.**

The first few tables provide some basic functionality for the application:

## repo

This table acts as a generic key-value store, used for repository metadata. It stores the schema version, the UUID of the timeline, and potentially other timeline-specific settings/options.

## data_sources

Numerous data sources are hard-coded into the application, and so at first this table seems unnecessary, but the values here are referenced by other tables so we use this table to normalize. In the future, data sources may also externally push data to a timeline, meaning that these rows may be added to.

## accounts

A legacy table from Timeliner, where data was primarily imported via API downloads. This functionality needs refurbishment if we are to use it in Timelinize, but the table would be useful (likely with changes) in that case.

## imports

Data that is ingested in batches belong to an "import". How these work and this table are currently being revised in a branch.

---

The next several tables start getting into the meat of the program. The schema describes 3 main concepts:

- **Entities:** An entity is a person, pet/animal, place or landmark, organization or company, etc. In practice, the vast majority of entities are people. Fundamentally, an entity has a name and maybe a picture.
- **Items:** An item is an actual data point in the timeline. This is the content. It's what we're here for.
- **Relationships:** Items and entities may be linked via descriptive and directional relationships.

## entity_types

There can be different kinds of entities, for example: person, pet, etc. This table simply normalizes them.

## entities

This table stores entities, which generally have a name and type (almost always "person"), but may also have a picture. We keep track of which import initially added the entity to the database. If there is a picture, its filename is stored in the table but the actual data is stored on disk next to the database in an assets folder.

One obvious problem is that this table does not contain enough information to properly identify entities and de-duplicate them. There may be multiple entities named "Matt", so how do you tell them apart? Or are they the same Matt, just from different data sources?

## attributes

An attribute is how we describe and identify entities. An attribute is essentially a name+value pair. Some are **identifying** attributes, and others are **identity** attributes. All identity attributes are identifying, but not all identifying attributes are the identity. An "identifying" attribute is any where the attribute's name+value can be used to identify an entity. An "identity" attribute is specifically the person's identity _on a data source_; there should only be one of these attributes per person per data source.

For example, an attribute with a name of `email_address` would contain a person's email address. Since an email address is globally unique, it is also considered an identifying attribute. The data source indicates this when it populates an entity's information:

```go
entity.Attributes = append(entity.Attributes, timeline.Attribute{
	Name:        timeline.AttributeEmail,
	Value:       emailAddress,
	Identifying: true, // if users IDs on this data source are their email address, this would be "Identity: true" instead
})
```

Similarly, the `phone_number` attribute can be identifying for most of today's phones, but can also group people in the case of a landline. Identifying attributes are marked as such so the processor can link entities across data sources. For example, if you import messages from both Android and iPhone chats, the people involved in the conversations can be recognized as the same person if their phone number is an identifying attribute. (They have the same phone number whether you did the chat on Android or iPhone.) This is why importing a contact list is so valuable: it often has multiple attributes about people, such as their email address(es), phone number(s), social media handles, and more. With that information, Timelinize can automatically recognize them across data sources and link them up as the same person.

Both email addresses and phone numbers are examples of attributes that could come in from any data source since so many services use them as part of a user's profile or account information.

Some attributes are specific to a particular data source, like `instagram_username`. This is also an identifying attribute, since presumably usernames are unique on Instagram and there's only one Instagram. And it's also the "identity" attribute for that data source: it is how Instagram identifies you (in the data we are able to get).

Other attributes (like `birth_date`) are not identifying, because many people can share the same birthday. But we can still put this in our database if we have it. It can be useful for disambiguating people with the same name.

Items and relationships will refer to attributes instead of entities because referring to an attribute gives us more information. So in the `items` and `relationships` table, you'll see we have columns like `attribute_id` and `[to|from]_attribute_id`. This is useful because, for example, a user has multiple phone numbers, but an item like a text message will be sent to/from one of those numbers specifically. If you just link directly to the entity, you lose that information and the phone numbers blend together, which may be undesirable.

Sometimes, entities have to be described directly (i.e. without any particular attribute).  In this case, a special attribute named `_entity` is used where the value is the ID of the entity in the `entities` table. It's a "pass-thru" attribute, and you'll see this where data sources don't provide any account or owner information; for example when importing a plain folder of photos, you just have to specify which entity they belong to, and there's no attribute in particular that's relevant.

## entity_attributes

This table links entities and attributes, or in other words, assigns/relates them to each other. Entities can have multiple attributes, and an attribute can be linked to multiple entities. Or it can be 1:1.

For example, an email address used only by Taylor, `taylor@gmail.com`, would be 1:1. But an email address like `taylorandtravis@gmail.com` could be a joint email account shared by both Taylor and Travis -- two entities -- so there would be two entries in this table for the same attribute. This makes it possible to attribute items to multiple entities. And of course, you can have multiple attributes for an entity: their birth date, email address, phone number, Instagram username, Twitter handle, Strava athlete ID, favorite color, etc.

## classifications

Items can be classified to describe what it is. For example: message, media (photo/video/audio), social, location, etc.

## items

Items are the crux of the database. Pretty much every field in an item row is optional and the program should still work. Items don't have to come from any particular data source or be part of a batch import. They don't have to be associated (via an attribute ID) with an entity, or even classified as any particular kind of thing. (You get the idea. It's just designed to be very flexible to accept as much data as possible.)

Items can be stored with their original IDs, which is the ID they were assigned from the original data source. For example, a tweet ID on Twitter. And if the item has a concept of a "location" on a data source, that can be stored as well. For example, files imported from a folder have their filepath.

There's also an "intermediate location" which is distinct from the "original" location. This was needed with iPhone imports. You have to first back up your iPhone before importing it into Timelinize. The data files, for example the pictures in your camera roll, have the original location they were on the iPhone, and then there's their location in the backup set. The location in the backup set is the **intermediate location**. Having both of these is useful for backtracking and being specific about where the file came from.

We also store the obvious fields: filename, timestamp, when the row was created, when it was modified/update, an optional note, and whether the item is hidden or deleted. These are, as with others, all optional.

There's actually 5 time fields:

- **`timestamp`** is the Unix millisecond epoch UTC timestamp when the _item content_ (not the row) was created/originated (or started).
- **`timespan`** is the Unix millisecond epoch UTC timestamp when the item _ends_ (if it spans time). In other words, `timestamp` would be the start, and `timespan` would be the end. The difference between the two is the duration.
- **`timeframe`** is like `timespan`, except using this field indicates the exact timestamp of the item is unknown or unclear. It takes place between `timestamp` and `timeframe`, but not necessarily spanning the whole window. For example, if you know an item happened in the year 1996, the timestamp would be Jan 1, 1996 00:00, and the timeframe would be Jan 1, 1997 00:00; in interval notation: `[timestamp, timeframe)`.
- **`time_offset`** is the offset of the previous 3 time fields in seconds east of UTC/GMT; i.e. the time zone. Encoding the time zone separately like this makes it possible to have consistent UTC timestamps to query, while also being able to perform queries in the local time if preferred.
- **`time_uncertainty`** indicates the approximate number of milliseconds error the time fields may have.

There are 4 data-related fields:

- **`data_type`**: The MIME/media type of the data. (e.g. "image/jpeg") The processor will try to determine this if the data source does not provide it.
- **`data_text`**: Text content of the item, if < 1 MB. Indexed, case-insensitively.
- **`data_file`**: For binary content or text that is > 1 MB, the content is stored in a file on disk instead of in the database. This is the location of the data file in the repository relative to the repository root.
- **`data_hash`**: The BLAKE3 checksum of the data file, if stored on disk. Helps detect changes or corruption. Also indexed so you can search by content hash.

There's a metadata field that stores arbitrary, JSON-encoded information that is good to have, but is not particularly important. For example, this is where EXIF data gets stored with photo items.

There are 5 position fields:

- **`longitude`** or the equivalent X-coord for the coordinate system
- **`latitude`** or the equivalent Y-coord for the coordinate system
- **`altitude`** or the equivalent Z-coord for the coordinate system
- **`coordinate_system`** is reserved for future use to indicate which coordinate system is being used, or on which world the coordinates refer to
- **`coordinate_uncertainty`** indicates the potential error of the coordinate values (in the same unit of the coordinates)

The `thumb_hash` field stores the bytes of a [ThumbHash](https://evanw.github.io/thumbhash/) that may become a visual preview of the item while it loads.

`original_id_hash` and `initial_content_hash` contain hashes of the item's original ID and content, respectively, when the item was first imported, even if it is later changed locally by the user. These are used to prevent duplication and to keep imports idempotent. If you modify an item in your timeline, then import all your data again, we don't want to import the items you changed again just because they changed. Then you'll have duplicates where one copy is unchanged, and the other is changed. Very confusing! These fields prevent that problem, assuming the item's ID or content remains unchanged in the latest import.

`retrieval_key` is used by data sources when an item may be imported piecewise, or a little bit at a time. For example, Google Takeout may separate a photo file from its sidecar metadata file across different archives. If you first import an archive file that contains only the metadata for a photo, and then later import a separate archive file that contains the actual photo, the data source will use the retrieval key when importing the photo to find the associated metadata that's already in the database. The retrieval key is considered opaque to the processor.

## relationships

The relationships table is a flexible way of drawing connections between items and entities (or items and items, or entities and entities). Relationships consist of the two sides (from/to if directional), a "relation", an optional value, an optional start/end, and optional metadata.

A relationship could be, for example, a reaction in a chat app to a message. It would go from an entity (the person who reacted) to an item (the message), with a value of what the reaction is (:+1: or :heart: for example), with a relation of "reacted" (see next table).

Start and end are timestamps used if the relationship has a start or end date.

## relations

Relations describe the nature of a relationship in a normalized way. They have a label (e.g. "attachment" or "reply"), directed (if the from-to order is important), and whether the relation causes a "subordinating" relationship. Subordinating means the item on the end of a directed relationship does not make sense on its own, e.g. an email attachment or a motion picture... items you wouldn't want to appear in search results without their "parent" item as it were.

---

There are more tables in the schema that are still very WIP features so much that I'm not going to spend much time documenting them yet.

---

There are also some views and triggers which have comments explaining why they are useful. They also improve performance!