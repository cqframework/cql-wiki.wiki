<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Measure Developer Hub</h1>
<p>Welcome to the Measure Developer community! This section is designed for those authoring quality measures, clinical decision support logic, and other CQL-based artifacts.</p>
<hr>
<h2>Getting Started</h2>
<h3>New to CQL?</h3>
<p>CQL is designed to be human-readable. If you can read and understand clinical guidelines, you can learn CQL.</p>
<p><strong>Your roadmap:</strong></p>
<ol>
<li>
<p><strong>Set up your tools</strong></p>
<ul>
<li>Install <a href="https://code.visualstudio.com/">VS Code</a></li>
<li>Add the <a href="https://github.com/cqframework/vscode-cql/wiki/User-Guide">CQL Plugin</a></li>
<li>Optional: Access <a href="https://madie.cms.gov/">MADiE</a> for CMS measure development</li>
</ul>
</li>
<li>
<p><strong>Learn the basics</strong></p>
<ul>
<li>Watch: <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Cooking with CQL Session 63 - Beginning CQL</a></li>
<li>Read: <a href="https://cql.hl7.org/">CQL Specification</a> - Start with Chapter 2 (Language Basics)</li>
<li>Reference: <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf">CQL Cheat Sheet</a></li>
<li>Reference: <a href="https://github.com/cqframework/cql-wiki/wiki/Using-CQL-With-Terminology-Servers">Using CQL With Terminology Services
</ul>
</li>
<li>
<p><strong>Study examples</strong></p>
<ul>
<li>Browse <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures">Example Measures</a></li>
<li>Review <a href="https://ecqi.healthit.gov/ecqms">Current eCQMs</a></li>
<li>Find a measure similar to yours and study its logic</li>
</ul>
</li>
<li>
<p><strong>Follow conventions</strong></p>
<ul>
<li>Apply <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions">Formatting Conventions</a></li>
<li>Use <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns">Authoring Patterns</a> for your data model</li>
</ul>
</li>
<li>
<p><strong>Get help</strong></p>
<ul>
<li>Ask questions on <a href="https://chat.fhir.org/#narrow/stream/179220-cql">chat.fhir.org #cql</a></li>
<li>Search <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&amp;A-Index---All-Categories">Cooking with CQL Q&amp;A</a></li>
<li>Email <a href="mailto:ecqi@lantanagroup.com">eCQI Support</a></li>
</ul>
</li>
</ol>
<hr>
<h3>Your First CQL Library</h3>
<p>Here's a simple CQL library structure to get started:</p>
<pre><code class="language-cql">library MyFirstMeasure version '1.0.0'

using FHIR version '4.0.1'

include FHIRHelpers version '4.0.1'

valueset "Diabetes": 'http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001'

define "Measurement Period":
  Interval[@2024-01-01, @2024-12-31]

define "Patient Has Diabetes":
  exists (
    [Condition: "Diabetes"] C
      where C.clinicalStatus ~ "active"
  )
</code></pre>
<p><strong>Next:</strong> Study the <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns">Authoring Patterns</a> for more examples.</p>
<hr>
<hr>
<h2>Core Topics</h2>
<h3>📝 Language Specification</h3>
<p>Complete reference for CQL syntax, operators, and functions.</p>
<ul>
<li><a>Data Types</a></li>
<li><a>Operators and Functions</a></li>
<li><a>Libraries and Dependencies</a></li>
<li><a>Terminology Integration</a></li>
</ul>
<h3>✍️ Authoring Guidelines</h3>
<p>Best practices for writing clear, maintainable CQL.</p>
<ul>
<li><a>Naming Conventions</a></li>
<li><a>Code Organization</a></li>
<li><a>Documentation Standards</a></li>
<li><a>Performance Considerations</a></li>
</ul>
<h3>📐 Measure Development Patterns</h3>
<p>Common patterns and approaches for quality measure development.</p>
<ul>
<li><a>Population Criteria</a></li>
<li><a>Stratification</a></li>
<li><a>Risk Adjustment</a></li>
<li><a>Episode-of-Care Measures</a></li>
</ul>
<h3>🧪 Testing &amp; Validation</h3>
<p>Tools and approaches for validating your CQL.</p>
<ul>
<li><a>Unit Testing</a></li>
<li><a>Test Case Development</a></li>
<li><a>Validation Tools</a></li>
<li><a>Common Pitfalls</a></li>
</ul>
<hr>
<h2>Advanced Topics</h2>
<ul>
<li><a>Performance Optimization</a></li>
<li><a>Complex Clinical Logic</a></li>
<li><a>Multi-Source Data Integration</a></li>
<li><a>Version Management</a></li>
</ul>
<hr>
<h2>Quick Reference</h2>
<h3>Essential Links</h3>

Resource | What You'll Find
-- | --
CQL Specification | Official language specification and reference
Formatting & Usage Wiki | Best practices, conventions, and community guidance
Cooking with CQL | 90+ tutorial sessions with recordings and Q&A
Example Measures | Published CMS eCQMs with validated CQL
VS Code CQL Plugin | Setup and usage guide for your authoring tool


<hr>
<h2>Data Model Resources</h2>
<p>Choose your data model and follow the corresponding patterns:</p>
<h3>FHIR (Recommended for new measures)</h3>
<ul>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns-QICore-v6.0.0">QI-Core 6.0.0 Patterns</a></strong></li>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns---QICore-v5.0.0">QI-Core 5.0.0 Patterns</a></strong></li>
<li><strong><a href="http://hl7.org/fhir/uv/cql/">Using CQL with FHIR IG</a></strong></li>
</ul>
<h3>QDM (Existing measures)</h3>
<ul>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/QDM-Related-Formatting-Conventions">QDM Authoring Patterns</a></strong></li>
<li><strong><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures#qdm-example-measures">QDM-based Measures</a></strong></li>
</ul>
<hr>
<h2>Learning Paths</h2>
<h3>Beginner Track</h3>
<ol>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 63: Beginning CQL</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 71: Operators and Functions</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 72: Deep Dive - Queries</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 70: Authoring Patterns</a></li>
</ol>
<h3>FHIR Track</h3>
<ul>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 76: Accessing Encounters and Medications</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 79: FHIRHelpers Review</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Session 88: Using CQL With FHIR</a></li>
</ul>