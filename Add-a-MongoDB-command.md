Adding a command is a simple task.

The application is using the official [MongoDB Node.JS Driver](https://mongodb.github.io/node-mongodb-native/).  
To add a command find the needed command in the [api documentation](http://mongodb.github.io/node-mongodb-native/2.2/api/) and then copy this simple "template":
```typescript
function commandName(request: connector.server.Request): Promise<RESULT_TYPE> {
	// return a Promise to the command result
}
COMMANDS.push((module: connector.components.ModuleBuilder) => {
	module
		.command("commandName", {
			title: "TITLE FOR THE COMMAND",
			returns: "RETURN TYPE",
			syntax: ["SYNTAX_RULE1", ...]
		})
		.endpoint("THE_URL_PATH")
		.handler(shared.createHandler(commandName));
});
```

## Examples

### list dbs
```typescript
function list(request: connector.server.Request): Promise<{ name: string }[]> {
	return shared.admin().then(admin => {
		return admin.listDatabases().then(obj => {
			return obj.databases.map(db => ({ name: db.name }));
		});
	});
}
COMMANDS.push((module: connector.components.ModuleBuilder) => {
	module
		.command("list", {
			title: "returns all of the databases in this mongo",
			returns: "dbs",
			syntax: "list dbs"
		})
		.endpoint("dbs")
		.handler(shared.createHandler(list));
});
```

### insert one document
```typescript
type Document = {
	[key: string]: any;
}
type SavedDocument = Document & { _id: string };
function insertOne(request: connector.server.Request): Promise<SavedDocument> {
	let doc = request.data("doc");

	if (typeof doc === "string") {
		doc = JSON.parse(doc);
	}

	return shared.db(request.data("dbname")).then(db => {
		return db
			.collection(request.data("collectionName"))
			.insertOne(doc)
			.then(result => Object.assign({}, doc, { _id: result.insertedId }));
	});
}
COMMANDS.push((module: connector.components.ModuleBuilder) => {
	module
		.command("insertOne", {
			title: "inserts a document",
			returns: "map",
			syntax: [
				"insert (doc map) into collection (collectionName string)",
				"insert (doc map) into collection (collectionName string) in (dbname string)"
			]
		})
		.method("post")
		.endpoint("{ dbname }/collection/{ collectionName }/insert-one");
});
```