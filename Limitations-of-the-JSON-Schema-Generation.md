# Limitations of the JSON Schema generation

Current limitations are:
* [Enums](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.5.1) are currently not generated. See [#38](https://github.com/highsource/jsonix-schema-compiler/issues/38).
* [Default values](http://json-schema.org/latest/json-schema-validation.html#rfc.section.6.2) are currently not generated. See [#39](https://github.com/highsource/jsonix-schema-compiler/issues/39).
* [`minItems`](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.3.2)/[`maxItems`](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.3.3) are currently not generated. See [#40](https://github.com/highsource/jsonix-schema-compiler/issues/40).
* [[JSON Schema for XML Schema]] is missing patterns for types like `xs:language` or `xs:token`.