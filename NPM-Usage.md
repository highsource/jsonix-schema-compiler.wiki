# NPM usage

The [Jsonix Schema Compiler package on NPM](https://www.npmjs.com/package/jsonix-schema-compiler) includes the schema compiler (under `lib/jsonix-schema-compiler-full.jar`). So you can invoke the schema compiler via [[command line|Command-Line Usage]] as follows:

```
java -jar node_modules/jsonix-schema-compiler/lib/jsonix-schema-compiler-full.jar schema.xsd
```

Typical usage is as follows:

* Make your package depend on `jsonix-schema-compiler`.
* Invoke the Jsonix Schema Compiler in the `scripts/postinstall`

## Example

```javascript
{
	"name": "mypackage",
	...
	"dependencies": {
		...
		"jsonix": "<VERSION>",
		"jsonix-schema-compiler": "<VERSION>"
		...
	},
	...
	"scripts": {
		...
		"postinstall" : "java -jar node_modules/jsonix/lib/jsonix-schema-compiler-full.jar schema.xsd"
		...
	}
	...
}
```