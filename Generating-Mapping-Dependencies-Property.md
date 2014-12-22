Jsonix mappings may [declare their dependencies](https://github.com/highsource/jsonix/wiki/Mapping-Dependencies) in the property `dependencies` (or `deps`) property.

Jsonix Schema Compiler automatically generates this property, for instance:

```javascript
var OWS_V_1_1_0 = {
  name: 'OWS_V_1_1_0',
  dependencies: ['XLink_V_1_0'],
  // ...
};
```

If the mapping does not have dependencies, no dependencies property will be generated.
