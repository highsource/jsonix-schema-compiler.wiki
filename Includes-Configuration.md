# Synopsis

```xml
<jsonix:includes>
	...
	<jsonix:type name="SomeType"/>
	...
	<jsonix:property name="AnotherType.someProperty"/>
	...
	<jsonix:element name="my:element"/>
	...
	<jsonix:dependencies-of-mapping ... />
	...
</jsonix:includes>
```

Includes types, properties, global elements or dependencies of other mappings into this mapping.

# Configuration elements

* `type` - include a type, see [[Including Types]].
* `property` - includes a property, see [[Including Properties]].
* `element` - includes a property, see [[Including Elements]].
* `dependencies-of-mapping` - includes dependencies of other mapping, see [[Including Dependencies of Other Mappings]].