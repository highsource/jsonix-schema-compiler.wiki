# NPM usage

The [Jsonix package on NPM](https://www.npmjs.com/package/jsonix) includes the schema compiler (under `lib/jsonix-schema-compiler-full.jar`). So you can invoke the schema compiler via [[command line|Command-Line Usage] as follows:

```
java -jar node_modules/jsonix/lib/jsonix-schema-compiler-full.jar schema.xsd
```

Typical usage is as follows:

* Make your package depend on `jsonix`.
* Invoke the Jsonix Schema Compiler in the `scripts/preinstall`


## Example


* Make 

```javascript
{
	"name": "mypackage",
	...
	"dependencies": {
		...
		"jsonix": "~<VERSION>"
		...
	},
	...
	"scripts": {
		...
		"preinstall" : "java -jar node_modules/jsonix/lib/jsonix-schema-compiler-full.jar schema.xsd"
		...
	}
	...
}
```