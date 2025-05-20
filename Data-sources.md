Data sources implement interfaces so that Timelinize can import from it.

Currently, Timelinize supports **file importers**, which are "pull-mode" data sources that get their data from files. These are compiled into the program. "Push-mode" data sources are planned (where you can implement the data source externally as a script or program that pushes its data to Timelinize via HTTP API).

To implement your own file importer data source, follow these instructions:

# Boilerplate

Choose a name for your data source. This is a universally-unique, snake_cased string that identifies the data source across the application. For example, `facebook` or `google_photos`.

Create a folder/package in the `datasources` directory named the same as your data source, but the Go package name should not have underscores.

Inside it, create a file, usually the same name with a `.go` extension, with this code, and customize accordingly:

```go
package exampledatasource

func init() {
	err := timeline.RegisterDataSource(timeline.DataSource{
		Name:            "example_data_source",
		Title:           "Human-readable Name",
		Icon:            "example_data_source.svg", // place in the _images directory
		Description:     "A description for benefit of the human",
		NewOptions:      func() any { return new(Options) }, // remove if your data source has no settings
		NewFileImporter: func() timeline.FileImporter { return new(FileImporter) },
	})
	if err != nil {
		timeline.Log.Fatal("registering data source", zap.Error(err))
	}
}

// Options configures the data source. Remove this if there are no settings to configure.
type Options struct {
	// fill out this struct for any settings; all fields should be
	// exported and use JSON struct tags since they will be wired
	// up with the UI; example:
	OwnerEntityID int64 `json:"owner_entity_id"`
}

// FileImporter implements the timeline.FileImporter interface.
// You can store any state in this struct that you need, but
// note that the instance used for recognizing is different
// from the one used for importing.
type FileImporter struct{}

// Recognize returns whether the file is supported.
func (FileImporter) Recognize(ctx context.Context, dirEntry timeline.DirEntry, params timeline.RecognizeParams) (timeline.Recognition, error) {
	return timeline.Recognition{}, errors.New("TODO: not implemented")
}

// FileImport imports data from a file.
func (fi *FileImporter) FileImport(ctx context.Context, dirEntry timeline.DirEntry, params timeline.ImportParams) error {
	// import the data from the file indicated by the DirEntry
	// according to the ImportParams (see the godocs for both).

	// to get the options for your data source, you can do something like this:
	// dsOpt := params.DataSourceOptions.(*Options)

	return errors.New("TODO: not implemented")
}
```

Note that you will be implementing the [`timeline.FileImporter`](https://pkg.go.dev/github.com/timelinize/timelinize@v0.0.6/timeline#FileImporter) interface.

# Import data source package

To register your data source with the application and make it available for use, make sure to add an underscore import to [main.go](https://github.com/timelinize/timelinize/blob/932831db47166e704c979c541b904f7ea083ae79/main.go#L25). This runs the package's `init()` which s

# Icon

Icons should be SVG format if possible, since they look best in all sizes. Place it in the `datasources/_images` folder and be sure to reference it in your DataSource struct that you register.

# The `Recognize()` method

_Recognizing_ is the process of determining whether your data source supports (or "recognizes") a given filepath. This is crucial so that the UI can show your data source as part of an import plan when relevant files/folders are selected by the user.

What happens is the user chooses a file path to have the import planner decide what to import and how to import it. The user may enable recursion, which walks a directory tree and optionally even traverses into archive files. For each file or directory that is visited during the walk, its filepath is passed into the Recognize method of every registered data source. That is the `DirEntry` argument.

Your `Recognize()` method simply needs to return whether your data source can import that file or folder. You'll return a [`timeline.Recognition`](https://pkg.go.dev/github.com/timelinize/timelinize@v0.0.6/timeline#Recognition) value, which contains a confidence score and an optional threshold related to matching directories.

The confidence score should be 1.0 if your data source is 100% certain you can import it, and 0 if it does not recognize the input at all. (In practice, most calls to this method return 0.)

The directory threshold, call it `N`, tells the import planner, "If (N*100)% of the files in the current directory being walked match this data source, we recognize the entire folder instead of its individual entries." This is useful when your data source may be, for example, a single file, but it is common to have a folder comprised mostly of files of that type. In that case, it can be much simpler overall, and less overwhelming for users, to match the whole directory rather than every individual file. Consider, for instance, the "media" data source that imports photos and videos, and a folder that contains a photo album with 1000 photos and videos in it. Instead of showing the user one thousand matches, we can show them just 1 match: the folder itself. This is called **consolidation** or **collapsing**.

The `Recognize()` method should never walk/iterate directory trees, because the import planner is already doing that. Hence, the directory threshold in the returned struct is a way to tell the import planner, after it completes its walk, when to assign the entire folder to the data source, rather than all its contents individually.

Typically, `Recognize()` implements any combination of 3 algorithms:

- **Filename match.** This is fast and easy (e.g. check the file extension), but can be less reliable. Still works most of the time.
- **Content match.** Inspect file contents to ensure the data format actually matches what can be processed. It's conventional to only check a small part of the file (like a header, or the first few bytes or lines), to avoid slowing down the import planner.
- **Directory structure match.** When the DirEntry represents a directory, this kind of match involves spot-checking a few files within for existence, and possibly certain contents, to see if the directory matches a known structure. Recognize must NOT walk (iterate) a directory, but spot-checking a couple/few files is fine.

**Note that opening files can be very expensive if within a `.tar` archive due to tar's lack of a file index. If one data source has a slow `Recognize()` function under any circumstances, ALL import planning will become slow.**

Whenever you return a non-zero Confidence value, there is a chance you will see that DirEntry passed to your `FileImport()` method.

# The `FileImport()` method

This is where the bulk of the work is done.

If your data source only supports an individual folder treated as a singular, structured entity; or only supports a single file (and not a whole folder of them), you can use the DirEntry directly to read the file with `dirEntry.Open()`.

However, if your data source supports _consolidation/collapsing_ of a directory, you will want to use traverse the directory and import every file you support. The `FileImport()` method _MAY_ walk/traverse directories.

`fs.Walk()` will only walk a single file if that's all it is, and if it's a directory, you can visit all the files you support. It is usually necessary to check that you support every file you visit if your `DirThreshold` in `Recognize()` is < 1.0. For example, you usually want to skip hidden files, files with an extension or header you don't support, etc. Once you are on a file you support, you can call `dirEntry.FS.Open(fpath)` (where `fpath` is an argument to your WalkFunc) to open the file.

Some other rules to keep in mind when implementing `FileImport()`:

- **Honor context cancellation.** Return if the context has an error or its Done channel is closed. It is customary to check this on every loop iteration.
- **Do not return until all sends to the pipeline channel have completed.** No more sends may happen upon returning, since the receiving goroutines spawned by the processor will be terminated, thus deadlocking the sends since there is no receiver; or the pipeline channel will be closed (which panics). If you spawn goroutines to send down the pipeline channel, you must wait on them to return before returning from `FileImport()`.
- **Make sure to honor the `ImportParams`.** This may constrain data to a certain timeframe, for example. You will also want to honor your own data source-specific options. These params also give you a logger to use, the prior checkpoint to load if set, and the pipeline channel down which you send items.

It is a good idea to send a Checkpoint as often as feasible. Not every checkpoint will be saved, but the processor will decide when it is helpful to save them (for performance -- it's okay if a few seconds of work are repeated when the job is resumed, for example, since imports are idempotent).

I recommend setting as much information on the `Item` and `Entity` structs as you can, including arbitrary metadata. It is best to use metadata keys used by other data sources for the same kind of metadata as much as possible. Some metadata keys are conventionally recognized by the application:

(TODO: finish this)

- Velocity (meters/second)
- Heading (degrees)
- Title
- Description
- Subject
