Data sources implement interfaces so that Timelinize can import from it.

Currently, Timelinize supports **file importers**, which are "pull-mode" data sources that get their data from files. These are compiled into the program. "Push-mode" data sources are planned (where you can implement the data source externally as a script or program that pushes its data to Timelinize via HTTP API).

To implement your own file importer data source, follow these instructions:

(TODO)