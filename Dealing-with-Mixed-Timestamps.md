If you are sitting at a computer in UTC-6, and you want to see items from a specific day recorded while in UTC-10, how do you do that correctly? If you search naively between the day's start and end timestamps, many systems will assume the current time zone. You'd end up with results including the last 4 hours of the day prior to the one you wanted, and the last 4 hours of the day you're searching would be excluded! This is due to the time zone shift from where you are relative to UTC, to where the items were timestampped relative to UTC. And of the results you do see, their timestamp might display 4 hours off from what you'd expect, because who's to say whether you want to see the times in the item's local time, or in your local time?

I didn't know this when I started writing Timelinize, but it turns out this is a hard problem in computer science and UX.

Broadly, there are 2 types of timestamps:

- **2025-01-02 03:04:05-0600** - Absolute timestamp (with a UTC offset / time zone)
- **2025-01-02 03:04:05** - Local timestamp ("wall time" without a time zone)

There are 3 kinds you will typically encounter as input from the wild:

- **2025-01-02 03:04:05-0600** - Full timestamp (absolute time with local time zone offset)
- **2025-01-02 03:04:05+0000** - UTC timestamp (absolute time, usually expressed as epoch timestamps in practice, e.g. `1735787045`)
- **2025-01-02 03:04:05** - Local timestamp ("wall time")

Still broadly speaking, there are typically 2 main kinds of queries related to times:

- **Local time queries** - Show results between two absolute times according to their local/wall times
	- e.g. "Show me all pictures taken on March 12, 2015, respective to each photo's local time zone."
- **Absolute time queries** - Show results between two absolute times according to a specific time zone
	- e.g. "Show me all pictures taken while Arizona experienced March 12, 2015."

Usually in consumer-facing apps like photo libraries, maps, etc, the user wants the first query -- the local time. They don't care where they are right now versus where the photo was taken, they just know they want pictures that were taken on a certain day, regardless of where. (And for a day of travel, the results may indeed span multiple days!)

I may be wrong, but after hours of study, experimentation, and consulting with other developers, it appears that there is no sure way to implement both types of queries for all 3 timestamp types and get correct results. This article explores why, and some possible workarounds (a.k.a. coping mechanisms :sob:).

(I assume you are already familiar with epoch timestamps.)

# Storage scheme

There's a lot of ways to store dates, with various pros and cons, and each database may have their own date types. Since this project uses sqlite which has no firm data types, I'll take a more type-agnostic approach: Unix epoch timestamps.

Regardless of the precision used, Unix epoch timestamps have numerous advantages:

- Compact integer type (8 bytes, as opposed to 20-30 bytes for string dates)
- Numerically stable (signed 64-bit ints can store any virtually timestamp even in milliseconds, or until 2262 if nanoseconds)
- Efficient date calculations/adjustments (adding and subtracting both durations and dates is simple integer arithmetic)
- No need for string parsing (easy to index, fast lookups)
- Universally supported (nearly every language/library/standard uses Unix epoch timestamps -- or can be easily adjusted for with a simple addition)

We'll call this Unix timestamp column `timestamp`.

The main downside* is:

- No time zone

and is often solved by storing the time zone as a separate column, like seconds east of UTC. We'll call this column `time_offset`.

_\* Some people consider lack of human readability a downside. I get it. But so much tooling supports automatically displaying Unix timestamps as strings, it almost doesn't matter. That's more of a separate UX problem, rather than actual technical utility._


# Absolute or local times

The problem becomes apparent when we decide what to store in our `timestamp` column:

- If we store timestamps as UTC time, we lose the ability to support wall timestamps, since UTC time can't be determined.
	- A timestamp for 19:00 UTC-10:00 gets stored as 9:00.
	- A timestamp for 19:00 (sans time zone) can't be stored correctly! Unless its time zone happens to be UTC...
- If we store timestamps as local time, we lose the ability to support UTC-only timestamps, since local time can't be determined.
	- A timestamp for 19:00 (sans time zone) will be stored as 19:00; i.e. it looks like a UTC time, but by our convention we know it's just the local time.
	- A timestamp for 19:00 UTC+00:00 can't be stored correctly! Unless the local time zone does happen to be UTC+00:00.

You will notice:

- Full timestamps supports both types of queries. We can always compute UTC or local time since we have the absolute time and the offset for the local time. Yay!
- UTC timestamps don't support local time queries.
- Wall timestamps don't support absolute time queries.

Standardizing to UTC is a common practice (shifting the time to UTC+00:00), but losing the time zone offset is tragic, since we can't perform many useful "local-time" queries.


# Queries

A typical query against epoch timestamps has the simplest form:

```sql
WHERE timestamp BETWEEN @start AND @end
```

This works if your start and end times, your stored timestamps, and the intent of your query are all either absolute or wall times. This is quite restrictive and doesn't accommodate both types of queries and all 3 types of timestamps.

We can factor in the time zones to support the other type of query:

```sql
WHERE timestamp + time_offset BETWEEN @start AND @end
```

(This may have performance implications; check your database and analyze the query plans to be certain.)

So now both types of queries are supported, but we're still left with the problem of how not all timestamps can resolve to the correct time offset.

A clever programmer might make `time_offset` nullable, so that a null value implies that the time zone is not known; i.e. the `timestamp` is wall time. (Or, if you're already storing the `timestamp` as wall time, a null `time_offset` implies that you aren't able to resolve the absolute time in any particular time zone including UTC.)


# Making time zones optional

If we adopt a convention of a null `time_offset` indicating an unknown time zone (and thus, `timestamp` is wall time -- not UTC), there are two issues:

- The second query above breaks, since `timestamp + NULL` is `NULL`.
- The results will be out of chronological order, since there's always one type of timestamp which can't conform to the convention (i.e. some results will be wall time, while others are absolute/UTC time).

We can fix the first issue with:

```sql
WHERE timestamp + COALESCE(time_offset, 0)
```

But the second issue remains a thorn in our side.

If we store the timestamps as UTC time, the wall timestamps will be out of order, or not even included in the search results.

If we store the timestamps as wall time, the UTC-only timestamps will be out of order, or not even included in the search results.

So what do we do?

# Cope

That's right, we give up!

I mean, really -- there's no way to solve the problem with timestamps alone.

The truth is, it doesn't actually matter what your storage scheme and query plans are, as long as they are correct (and ideally, efficient). You can take any approach we've discussed here, or any other, and encounter the same class of problem, just in different situations.

If you want local-time searches, you need wall times, OR absolute times with local offsets (time zone).

If you want absolute-time searches, you need absolute times, OR wall times with UTC offsets.

## Guess offsets

One alternative is to try to fill in missing offsets. This involves guessing, and you have to decide how tolerant you are of errors.

One technique [PhotoStructure uses](https://github.com/photostructure/exiftool-vendored.js/blob/HEAD/docs/DATES.md) is to assume a time zone from "sibling" or neighboring data points that do have a time zone.

If the data has an associated geocoordinate, you can deduce the time zone with quite a high degree of accuracy. Yes, I've seen the [video](https://www.youtube.com/watch?v=-5wpm-gesOY) and [the comic](https://xkcd.com/2867/) and realize it's truly an impossible task to always be correct with time zones. But generally, for most of the world, and most timestamps in our generation, you can usually get the right time zone via a geopoly lookup.

You can also just assume a time zone, like the system's current time zone. If you have a server-client model, you might want to get the client's time zone rather than the server's. Or let the user choose a default time zone! But this is all a totally blind guess and will all be wrong often enough, so I recommend not storing data like this. If you want to blindly assume a time zone, do it as part of your search queries to avoid codifying incorrect information.

If you do encode a guessed time zone, it's probably a good idea to indicate somehow that it was inferred and may not be accurate. (Users could later correct it manually if they wanted to, or understand why something appears out of place.)


## Expose user controls

Another option is to give the user more agency regarding time zone handling.

If the search UI has a date/time picker, consider adding a time zone picker as well. Let the options be:

- No time zone (use wall times, i.e. `time_offset` is NULL)
- Current time zone (system offset)
- Specific time zone (let user type or select a specific one)
- Context-based (if relevant; for example, if showing a map, use the time zone at the center of the map viewport)

This way, the user can always know what to expect*, and you don't have to guess or assume. It lets the user choose what kind of search they want to do.

_\* Most users don't, in fact, understand time zones._


## Hybrid queries

If time zone controls might overwhelm your users (let's face it, we don't understand them, they definitely don't), you could instead try to do both queries at the same time: union results that fit within both absolute and local query bounds.

That means, if the bounds are `2025-01-02 00:00:00 <= timestamp < 2025-01-03 00:00:00` (notice how there's no time zone), retrieve all results between those timestamps, whether they have wall time or UTC time. This might look like*:

```sql
WHERE timestamp BETWEEN @start AND @end
	OR timestamp - COALESCE(time_offset, 0) BETWEEN @start AND @end
```

_\* Again, check performance here; you might find a special index is helpful, or using `UNION ALL` instead of `OR`._

Because the query is technically ambiguous, the query is arguably correct in that either way you interpret it, it has all the results.  ("Hey, you didn't tell me a time zone, so I had to assume you meant these bounds are either wall time or UTC!")

However, this has significant problems as well:

- Ordering. If you mix wall time and absolute time results, those two groups will be offset from each other by up to 12 hours. On average, depending on how close the offset is to UTC, some or most of the results from both groups will interleave (out of order), and both ends of the spread will likely be distinctly one or the other type of timestamp. You can't order them properly because you don't know which offsets to use for the wall times!
- Inexplicable results. When you display the results' timestamps, some will appear to be out of the bounds of the search, depending on what the user expected.


# Review

We discussed several ways to store and reason about timestamps, all of which can be used with the right logic around it. You have to decide how much **control** to give users, how **correct** you want the database and queries to be, and how much **clarity** you want to have of your data.

You can mix both kinds of timestamps (local times and absolute times) in your database -- especially if it's better to keep what information you do have, rather than dropping it completely -- but you have to know which one you've got and handle it accordingly. Using a separate `time_offset` nullable column is one way of doing this.

There is no substitute for knowing the local time zone for each timestamp. Guessing may be acceptable, and geolookups or referencing neighboring data can be good guesses for many applications. For everything else, I think you _have_ to decide what your time queries _really_ mean, and consider what the user intends/expects, or give them controls to choose.

And if you do the unthinkable and mix the results with hybrid queries, ...

# What Timelinize does

Timelinize has these columns:

- `timestamp` - The Unix epoch timestamp as milliseconds UTC. This is an absolute instance in time that is standardized and correct. This consisetency ensures compatibility with other systems and helps ensure proper ordering.
- `time_offset` - Number of seconds east of UTC. This helps us recover the local wall time of the item. We almost always use this for display. As a special case, null means that we don't know the absolute time, and the `timestamp` column is to be interpeted as wall time. The UI and logic of our queries and code need to account for this possibility, as discussed above.
- `time_offset_origin` - A character code that indicates why/how we inferred a time zone. If an item comes in with with only local or UTC time, we try to infer the local time zone using contextual information. For example, a `G` means we used geocoordinates to look up the time zone.