# Synopsis

```xml
<jsonix:excludes>
	...
	<jsonix:type name="SomeType"/>
	...
	<jsonix:property name="AnotherType.someProperty"/>
	...
	<jsonix:element name="my:element"/>
	...
</jsonix:excludes>
```

Excludes types, properties or global elements from this mapping.

# Configuration elements

* `type` - excludes a type, see [[Excluding Types]].
* `property` - excludes a property, see [[Excluding Properties]].
* `element` - excludes a property, see [[Excluding Elements]].