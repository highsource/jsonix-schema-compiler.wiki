# Jsonix Schema Compiler #

Generates [Jsonix](https://github.com/highsource/jsonix) mappings and [JSON Schema](http://json-schema.org/latest/json-schema-validation.html) for XML Schemas.

Example:

```
java -jar jsonix-schema-compiler-full.jar
    -generateJsonSchema
    -p PO
    schemas/purchaseorder.xsd
```

Generates:

* `PO.js` - Jsonix mappings
* `PO.jsonschema` - JSON Schema 

Documentation:

* [[Usage]]
* [[Basic Concepts]]
* [[Generation]]
* [[Configuration]]
* [[Advanced Topics]]
* [[Sample Projects]]
* [[Development]]
