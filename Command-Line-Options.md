# Command Line Usage #

Jsonix Schema Compiler command-line tool is based on the [XJC](https://docs.oracle.com/javase/6/docs/technotes/tools/share/xjc.html), JAXB Schema Compiler.

## Usage ##

```
java -jar jsonix-schema-compiler-full.jar [-options ...] \
  <schema file/URL/dir/jar> ... [-b <bindinfo>] ...
```




## Options ##

## Main options ##

* `-nv` - do not perform strict validation of the input schema(s).
* `-b <file/dir>` - specify external bindings files (each `<file>` must have its own `-b`). If a directory is given, `**/*.xjb` is searched.
* `-d <dir>` - generated files will go into this directory.
* `-p <pkg>` - specifies the target package.
* `-httpproxy <proxy>` - set HTTP/HTTPS proxy. Format is `[user[:password]@]proxyHost:proxyPort`.
* `-httpproxyfile <f>` - works like `-httpproxy` but takes the argument in a file to protect password.
* `-catalog <file>` - specify catalog files to resolve external entity references. Supports TR9401, XCatalog, and OASIS XML Catalog format.
* `-encoding <encoding>` - specify character encoding for generated source files.
* `-disableXmlSecurity` - disables XML security features when parsing XML documents.
* `-contentForWildcard` - generates content property for types with multiple xs:any derived elements.
* `-xmlschema` - treat input as W3C XML Schema (default).
* `-relaxng` - treat input as RELAX NG (experimental, unsupported).
* `-relaxng-compact` - treat input as RELAX NG compact syntax (experimental, unsupported).
* `-dtd` - treat input as XML DTD (experimental, unsupported).
* `-wsdl` - treat input as WSDL and compile schemas inside it (experimental, unsupported).
* `-verbose` - be extra verbose.
* `-quiet` - suppress compiler output.
* `-help` - display the help message.
* `-version` - display version information.
* `-fullversion` - display full version information.

### Jsonix Schema Compiler specific options ###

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

## Examples #

```
java -jar jsonix-schema-compiler-full.jar -compact -logLevel TRACE -d mappings purchaseorder.xsd -b bindings.xjb
```

Compiles the `purchaseorder.xsd` schema using the `bindings.xjb` file and writes the generated files to the `mappings` directory. Generated mappings will use the compact naming (`-compact`), schema compiler will use the `TRACE` log level when compiling (you'll get a very verbose output).

***
