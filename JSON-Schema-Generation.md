# JSON Schema generation

**Warning:** JSON Schema generation is an experimental feature. Please use with caution and file issues if you encounter any problems.

Jsonix Schema Compiler supports the generation of the [JSON Schema](http://json-schema.org/latest/json-schema-core.html) alongside with Jsonix mappings.  
The generated JSON Schema naturally matches the generated Jsonix mappings. It can be used to validate JavaScript objects after you unmarshall them from XML or before you marshall the as XML.

## Generating JSON Schema

You can turn on JSON Schema generation with one of the following options:

* Use `-generateJsonSchema` or `-Xjsonix-generateJsonSchema` [[command line options|Command-Line usage]] or [[XJC plugin arguments|XJC Plugin Usage]].
* Alternatively add `<jsonix:jsonSchema .../>` to your configuration on the top level or within `<jsonix:module .../>` configuration elements.

Example:

```
java -jar node_modules/jsonix-schema-compiler/lib/jsonix-schema-compiler-full.jar
  -generateJsonSchema
  -d mappings
  schemas/purchaseorder.xsd
  -b bindings 
```