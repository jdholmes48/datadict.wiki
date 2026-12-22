<html><head></head><body><h1>Architecture</h1>
<p>datadict is built around <strong>ports and adapters</strong> (also called hexagonal architecture). A small core knows nothing about frameworks or databases. Everything specific to Spring, MongoDB or JPA lives in adapter modules that plug into the core through interfaces.</p>
<p>The full reasoning is in <a href="https://github.com/jdholmes48/datadict/blob/main/docs/adr/0001-ports-and-adapters.md">ADR 0001: Ports and adapters, with compile-time generation</a>.</p>
<h2>The big picture</h2>
<img width="1520" height="752" alt="architecture" src="https://github.com/user-attachments/assets/576d3fe7-df77-4772-907c-8f5be6aa4378" />
<ul>
<li><strong>Driving adapters</strong> start work: the processor generates a dictionary, the starter serves it, the Maven plugin compares two versions, the MCP server answers agent queries.</li>
<li><strong>Driven adapters</strong> do work the core asks for: a dialect reads one database's mapping annotations, the baseline store loads a previous dictionary, the introspector reads a live database.</li>
</ul>
<h2>The core</h2>
<p><code>datadict-core</code> holds:</p>
<ul>
<li><strong>The canonical model.</strong> Database-neutral records such as <code>Dictionary</code>, <code>EntityDescriptor</code>, <code>FieldDescriptor</code>, <code>IndexDescriptor</code> and <code>Relationship</code>. Every field has a <code>LogicalType</code> (STRING, INTEGER, TIMESTAMP, REFERENCE and so on) plus a <code>nativeType</code> that keeps the store's own name for it, such as <code>ObjectId</code>.</li>
<li><strong>The ports.</strong> Interfaces that adapters implement or call (below).</li>
<li><strong>Policies.</strong> The diff engine, the redaction rules behind view levels, and the example linter.</li>
</ul>
<p>The core has <strong>no third-party dependencies</strong>. An ArchUnit test fails the build if anything in it imports Spring, MongoDB, BSON, JPA or Hibernate.</p>
<h3>Keeping the model neutral</h3>
<p>Some features exist in only one store, such as MongoDB TTL indexes. Instead of adding Mongo-specific fields to the shared model, they go in a <code>dialectAttributes</code> map on the relevant element. This keeps the model from turning into "MongoDB with extra steps" and is what lets JPA arrive later without core changes.</p>
<h2>Ports</h2>

Port | Kind | Implemented by | Called by
-- | -- | -- | --
MappingDialect | Driven | MongoDB dialect, JPA dialect (later) | Annotation processor
SchemaIntrospector | Driven | MongoDB introspector (0.2) | Drift detection
BaselineStore | Driven | File and release-artifact stores (0.2) | Maven plugin
GenerateDictionary | Driving | Core | Annotation processor
QueryDictionary | Driving | Core | Starter, MCP server
DiffDictionaries | Driving | Core | Maven plugin
DetectDrift | Driving | Core | Starter, Maven plugin

</body></html>