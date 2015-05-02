# Understanding the generated JSON Schema

If you've [[turned on the JSON Schema generation|Turning on JSON Schema Generation]], Jsonix Schema Compiler will produce one more JSON Schema files for each your modules according to the [[configuration|JSON Schema Configuration]].

# Single-mapping module

We'll start with a single-maping module, that is, a module which contains just one mapping (see [[Modules and Mappings]] for more information).

The JSON Schema for a single-mapping module will contain:

* the [`id`](http://json-schema.org/latest/json-schema-core.html#rfc.section.7.2.2) of the schema (see [[Mapping Configuration]]);
* the [`definitions`](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.5.7) sections which declares complex and enum types;
* the [`anyOf`](http://json-schema.org/latest/json-schema-validation.html#rfc.section.5.5.4) section which lists possible top-level elements as qualified name/expected value type pair.

Here's what it looks like:

```json
{
    "id":"MyMapping.jsonschema#",
    "definitions":{
        "MyComplexType":{ "type":"object", ... },
        "MyEnumType":{ "type":"string", ... },
        ...
    },
    "anyOf":[
        {
            "type":"object",
            "properties":{
                "name":{
                    "$ref":"http://www.jsonix.org/jsonschemas/w3c/2001/XMLSchema.jsonschema#/definitions/QName"
                },
                "value":{
                    "$ref":"#/definitions/MyComplexType"
                }
            },
            "elementName":{
                "localPart":"myComplexElement",
                "namespaceURI":""
            }
        },
        ...
    ]
}
```

# Multi-mapping module

If the module contains several mappings, it's structure will be a bit more complex:

* the module schema will get its own schema `id` (see [[Module Configuration]]);
* the `definitions` sections will contain schemas for individual mappings;
* the `anyOf` section will refer to the schemas of the individual mappings via `$ref` - `id`.

Here's what it looks like:

```json
{
    "id":"A_B.jsonschema#",
    "definitions":{
        "A":{"id":"A.jsonschema#", "definitions" : {...}, "anyOf" : [ ... ]},
        "B":{"id":"B.jsonschema#", "definitions" : {...}, "anyOf" : [ ... ]}
    },
    "anyOf":[
        { "$ref":"A.jsonschema#" },
        { "$ref":"B.jsonschema#" }
    ]
}
```