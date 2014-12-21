# Command Line Options #

* `-defaultNaming` (alias `-Xjsonix-defaultNaming`) - default naming strategy. Possible values are:
  * `STANDARD` - standard naming (default).
  * `COMPACT` - compact naming.
* `-compact` (alias -`Xjsonix-compact`) - generate compact naming by default. This is the same as `-defaultNaming COMPACT`, left for backwards compatibility.
* `-logLevel` (alias `-Xjsonix-logLevel`) - sets the logging level. Possible values are:
  * `TRACE`
  * `DEBUG`
  * `INFO` - default
  * `WARN`
  * `ERROR`