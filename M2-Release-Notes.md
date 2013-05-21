DRAFT

##  Added features of M2 - Operational

**org.openntf.domino.transactions**
* org.openntf.domino.Database.startTransaction() returns org.openntf.domino.transactions.DatabaseTransaction
_Indicates to the NSF that Document updates should be cached until the transaction is explicitly committed or rollbacked. This includes field changes as well as document deletions._

* DatabaseTransaction.commit();
_Calls .save() and .remove() on all transaction-cached Documents in the current NSF_

* DatabaseTransaction.rollback();
_Reverts all changes to Documents within the transaction._

**org.openntf.domino.graph**
* org.openntf.domino.graph.DominoGraph implements com.tinkerpop.blueprint.Graph, MetaGraph, TransactionalGraph
* org.openntf.domino.graph.DominoElement implements com.tinkerpop.blueprint.Element
* org.openntf.domino.graph.DominoVertex implements com.tinkerpop.blueprint.Vertex
* org.openntf.domino.graph.DominoEdge implements com.tinkerpop.blueprint.Edge

**org.openntf.domino**
* org.openntf.domino.Document.getItemValue(String name, Class<?> expectedType)
_Provides explicit type-conversion from NSF native storage API to Java type of your choice. For instance, rather than always returning a Vector of Doubles, you can call Document.getItemValues("foo", int[].class) and the stored doubles will be returned as an array of primitive ints._

**org.openntf.domino.xsp XPages OSGi plugin**
* Add org.openntf.domino.xsp=godmode to your Notes.ini file to override implicit "session" and "database" variables with OpenNTF versions. This will cause Document and View data sources to also work with the OpenNTF implementation.

* All extended methods for openntf.domino objects are visible in SSJS including typeahead in the editor.

**Annotations**
* @Legacy
_Indicates a class or method that is a legacy approach and should be replaced with something more up to date._

* @Incomplete
_Indicates a class or method that is still in progress._


## Not yet operational
* org.openntf.domino.big.BigNoteCollection
_For use with note collections that span across multiple NSFs_

* org.openntf.domino.schema.DatabaseSchema
_Document & Item type-enforcement and validation API. Will save schema information as a file resource as part of the database template. Allows for overloading Database.createDocument(String doctype) that returns a document pre-structured to match the schema. Puts simple validation at the API level so that it can be used by all higher-level processes (DOTS, Agents, XPages, CompApps, etc)_

* org.openntf.domino.thread.DominoChildThread
_Thread type allowing shared Notes Objects across threads via explicit locks. This is extremely dangerous, and requires thread joining to ensure correct auto-recycling threads. Use only if you'd like to contribute to fixing it, because it WILL crash on you._


## Important fixes
* Fixed a leak in DateTime handling to force recycle on temporary C++ objects when passed as arguments.
* Fixed a race condition when iterating lots of Item vectors from Document.getItems()