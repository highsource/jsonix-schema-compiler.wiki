# Using binding files

* Use the `jaxb:schemaBinding` element to specify the package name for your schema.
* Use the specified package name to associate mappings with this schema.

## Example

Assume we have a schema defined in the `schema.xsd` file. In the example below we use binding files to associate the package name `com.acme.foo.myschema` with this schema. Later on we use this package name (`com.acme.foo.myschema`) to configure a mapping named `MySchema` for our schema. This mapping will be included into the module named `MyModule`. As there's no output configured, default will apply and we'll get the `MyModule.js` with standard naming.

```
<jaxb:bindings
	version="1.0"
	xmlns:jaxb="http://java.sun.com/xml/ns/jaxb" 
	xmlns:xs="http://www.w3.org/2001/XMLSchema" 
	xmlns:jsonix="http://jsonix.highsource.org/customizations"
	jaxb:extensionBindingPrefixes="jsonix">

	<jaxb:bindings schemaLocation="schema.xsd" 
		node="/xs:schema">

		<jaxb:schemaBindings>
			<jaxb:package name="com.acme.foo.myschema"/>
		</jaxb:schemaBindings>

		<jsonix:module name="MyModule">
			<jsonix:mapping package="com.acme.foo.myschema" name="MySchema"/>
		</jsonix:module>		
	</jaxb:bindings>
</jaxb:bindings>
```