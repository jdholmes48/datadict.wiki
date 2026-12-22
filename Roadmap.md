<html><head></head><body>
<p><b>datadict</b> is built in milestones. Each one ends with something you can use, and each builds on the one before it.</p>
<p>Progress is tracked in <a href="https://github.com/jdholmes48/datadict/milestones">GitHub milestones</a>. This page explains what each milestone delivers and why it comes in that order.</p>

Milestone | Theme | Status
-- | -- | --
0.1 | Generate and explore | 🚧 In progress
0.2 | Catch breaking changes | Planned
0.3 | AI coding agents | Planned
1.0 | Beyond MongoDB | Planned


<hr>
<h2>0.1: Generate and explore</h2>
<p><strong>Goal:</strong> turn your entity classes into a data dictionary at build time, and browse it securely.</p>
<p><strong>Phase 1: compile-time generation ✅ Done</strong></p>
<ul>
<li>Database-neutral canonical model and ports in <code>datadict-core</code></li>
<li>Annotation processor that writes <code>META-INF/datadict/data-dictionary.json</code></li>
<li>MongoDB dialect for Spring Data mapping annotations</li>
<li>Javadoc as descriptions, plus <code>@DataField</code> and <code>@DataEntity</code> metadata</li>
<li>Jakarta Validation constraints</li>
<li>Example linter that blocks realistic personal data in examples</li>
<li>Contract tests every dialect must pass</li>
</ul>
<p><strong>Phase 2: Spring Boot starter 🚧 In progress</strong></p>
<ul>
<li>Read-only REST API, including JSON Schema export</li>
<li>Browser UI: search, filters for PII, indexed and deprecated fields, field details</li>
<li>Two view levels: <code>INTERNAL</code> sees everything; <code>RESTRICTED</code> never sees PII markers, source locations or internal fields</li>
<li>Off by default, and Spring Security required</li>
<li>Sample application</li>
<li><strong>First release to Maven Central</strong></li>
</ul>
<p><strong>Why first:</strong> generation is the foundation everything else reads from, and the UI makes the value visible straight away.</p>
<hr>
<h2>0.2: Catch breaking changes</h2>
<p><strong>Goal:</strong> stop schema changes from breaking things quietly.</p>
<p><strong>Phase 3: Maven plugin</strong></p>
<ul>
<li>Compares each build's dictionary with the last release</li>
<li>Classifies changes as breaking, deprecation, compatible or added. Breaking includes a removed field, a changed stored name, a narrowed type, or a field that became required</li>
<li><code>failOn</code> setting to fail CI on breaking changes, plus an approvals file for intended ones</li>
<li>Markdown and JSON reports for pull requests</li>
</ul>
<p><strong>Phase 4: drift detection</strong></p>
<ul>
<li>Reads the live MongoDB database's indexes and validators</li>
<li>Flags drift: indexes declared in code but missing in the database, and the reverse</li>
<li>Shown in the UI and API</li>
</ul>
<p><strong>Why next:</strong> once the dictionary exists on every build, comparing two builds is cheap, and catching a breaking rename in CI is the feature most teams ask for.</p>
<hr>
<h2>0.3: AI coding agents</h2>
<p><strong>Goal:</strong> let AI coding agents understand your data model before they write queries.</p>
<p><strong>Phase 5: MCP server</strong></p>
<ul>
<li>Read-only tools: list entities, describe an entity, find fields, find PII fields (internal view only)</li>
<li>Authentication and rate limits</li>
<li>Same redaction as the UI, enforced by the core</li>
<li>Descriptions and examples marked as untrusted data, to guard against prompt injection through Javadoc</li>
</ul>
<p><strong>Why here:</strong> it reuses the query and redaction work from 0.1, so it adds a new audience at low cost.</p>
<hr>
<h2>1.0: Beyond MongoDB</h2>
<p><strong>Goal:</strong> prove the architecture is truly database-neutral, and stabilize the API.</p>
<p><strong>Phase 6: JPA dialect and 1.0</strong></p>
<ul>
<li>JPA dialect for <code>@Entity</code>, <code>@Table</code>, <code>@Column</code>, relationships and embedded types</li>
<li>Passes the same contract tests as the MongoDB dialect, with no changes to the core</li>
<li>Documentation site and a security threat model</li>
<li>API stability: after 1.0, breaking changes only in major versions</li>
</ul>
<p><strong>Why last:</strong> adding a second database without touching the core is the real test of the design.</p>
<hr>
<h2>Ideas under consideration</h2>
<p>Not scheduled yet. Interest in <a href="https://github.com/jdholmes48/datadict/issues">Issues</a> helps decide what comes next.</p>
<ul>
<li>Gradle plugin alongside the Maven plugin</li>
<li>Kotlin data class support</li>
<li>Spring Boot 3.5 compatibility (its open-source support has ended, so only if there's demand)</li>
<li>Exporting the dictionary as Markdown for docs sites</li>
<li>Additional databases beyond what JPA covers</li>
</ul>
<p>Have an idea? <a href="https://github.com/jdholmes48/datadict/issues/new">Open an issue</a> describing the problem it solves.</p></body></html>