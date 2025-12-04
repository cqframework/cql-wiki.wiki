<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Digital HEDIS® Hub--DRAFT Content</h1>
<p>Welcome to the unofficial Digital HEDIS® community hub. This page is intended to orient clients implementers, plans, vendors, and partners to key concepts, timelines, and resources for NCQA's digital quality transition. The official documentation can be found on the NCQA site</p>
<hr>
<h2>Getting Started</h2>
<h3>New to Digital HEDIS®?</h3>
<p>Digital HEDIS® refers to HEDIS® measures delivered as digital quality measures (dQMs), with official CQL/FHIR logic and artifacts available through NCQA's Digital Content Services (DCS).</p>
<p><strong>Your roadmap:</strong></p>
<ol>
<li>
<p><strong>Understand digital quality basics</strong></p>
<ul>
<li>Read <a href="https://www.ncqa.org/resources/digital-quality-measures-overview/">NCQA's overview of digital quality measures</a></li>
<li>Review <a href="https://www.ncqa.org/hedis/">HEDIS® and Future of HEDIS®</a> pages for context on the digital roadmap</li>
</ul>
</li>
<li>
<p><strong>Grasp what "digital HEDIS®" includes</strong></p>
<ul>
<li>Learn how NCQA packages <a href="https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/">dQMs with CQL/FHIR</a></li>
<li>Review <a href="https://www.ncqa.org/digital-quality-transition/">Digital Quality Transition guidance</a> for timelines and expectations</li>
</ul>
</li>
<li>
<p><strong>Explore Digital Content Services (DCS)</strong></p>
<ul>
<li>Review the <a href="https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf">DCS Customer Handbook</a> for FHIR requirements and implementation phases</li>
<li>Check <a href="https://wpcdn.ncqa.org/www-prod/Digital-Content-Services-Marketing-Guidelines-April-2025.pdf">DCS marketing guidelines</a> for product references</li>
</ul>
</li>
<li>
<p><strong>Watch key overview sessions</strong></p>
<ul>
<li><a href="https://www.ncqa.org/videos/digital-quality-transition-update-may-2025/">Digital Quality Transition Update</a></li>
<li><a href="https://www.ncqa.org/videos/hedis-core-implementation-guide-walkthrough/">HEDIS® Core Implementation Guide (IG) Walkthrough</a></li>
<li><a href="https://www.ncqa.org/videos/digital-content-services-an-overview-for-measure-certification-customers/">DCS Overview</a></li>
<li><a href="https://www.ncqa.org/videos/ncqa-digital-measure-execution-demo/">Digital Measure Execution Demo</a></li>
</ul>
</li>
<li>
<p><strong>Connect with the broader ecosystem</strong></p>
<ul>
<li>Explore the <a href="https://www.ncqa.org/ncqa-digital-hedis-directory/">NCQA Digital HEDIS® Directory</a> for active implementers</li>
<li>Review partner content like <a href="https://www.smiledigitalhealth.com/our-blog/understanding-the-shift-to-digital-hedis-key-terms-and-concepts">Smile Digital Health blogs</a></li>
</ul>
</li>
</ol>
<hr>
<h2>Your First Digital HEDIS® Implementation</h2>
<p>A typical digital HEDIS® implementation follows this pattern:</p>
<pre><code>Digital HEDIS® Starter Concept:

1. Select one or two dQMs from your NCQA license
2. Confirm your FHIR data layer meets HEDIS® Core FHIR IG requirements
3. Stand up DCS application in non-production environment
4. Execute test runs against synthetic or sampled data
5. Compare digital results with traditional rates
6. Document data gaps and mapping issues
7. Plan for scaled rollout
</code></pre>
<p>For detailed implementation steps, see the <a href="https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf">DCS Customer Handbook</a> and <a href="https://www.ncqa.org/programs/data-and-information-technology/digital-content-services/the-path-to-digital-hedis/">Path to Digital HEDIS®</a>.</p>
<hr>
<h2>Core Topics</h2>
<h3>📝 Digital HEDIS® Fundamentals</h3>
<p><strong>What are HEDIS® dQMs?</strong></p>
<ul>
<li><a href="https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/">Digital quality measures</a> delivered as self-contained packages</li>
<li>Include narrative specifications and official CQL/FHIR logic</li>
<li>Designed to reduce interpretation burden and increase consistency</li>
</ul>
<p><strong>Why FHIR + CQL?</strong></p>
<ul>
<li>Aligns with <a href="https://www.ncqa.org/resources/digital-quality-measures-overview/">interoperability standards</a></li>
<li>Enables quality logic to run directly on standardized digital data</li>
<li>Supports real-time or near real-time measurement</li>
</ul>
<p><strong>Roadmap and Timeline</strong></p>
<ul>
<li>Multi-year transition with <a href="https://www.ncqa.org/hedis/the-future-of-hedis/">HEDIS® becoming fully digital</a> by approximately 2030</li>
<li>Hybrid methods phasing out</li>
<li>More measures moving to ECDS and digital-only reporting</li>
</ul>
<h3>✍️ Operational &amp; Governance</h3>
<p><strong>Reporting Requirements:</strong></p>
<ul>
<li>Relationship between traditional and <a href="https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/">parallel digital reporting</a></li>
<li>Digital HEDIS® interaction with audits and validation</li>
<li>Certification expectations for CQL engine platforms</li>
</ul>
<p><strong>Data Quality:</strong></p>
<ul>
<li><a href="https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/">Automated data quality assessment</a> requirements</li>
<li>Integration with HEDIS® audits</li>
<li>Building trust in digital data</li>
</ul>
<h3>📐 Technical Architecture &amp; Data</h3>
<p><strong>FHIR Requirements:</strong></p>
<ul>
<li>HEDIS® Core FHIR IG requirements per <a href="https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf">DCS Customer Handbook</a></li>
<li>Producing, staging, and validating FHIR data</li>
<li>Mapping from source systems (claims, clinical, ECDS, HIE)</li>
</ul>
<p><strong>CQL Integration:</strong></p>
<ul>
<li>Understanding CQL logic in HEDIS® measures</li>
<li>CQL engine selection and configuration</li>
<li>Testing CQL execution with your data</li>
<li><a href="https://www.ncqa.org/resources/intro-to-cql/">Introduction to CQL for HEDIS®</a></li>
</ul>
<h3>🧪 Testing &amp; Validation</h3>
<p><strong>Implementation Testing:</strong></p>
<ul>
<li>Test executions and <a href="https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/">parallel reporting</a></li>
<li>Extended environments for validation</li>
<li>Automated data quality checks</li>
</ul>
<hr>
<h2>Advanced Topics</h2>
<h3>Digital Strategy and Data Modernization</h3>
<ul>
<li>Using digital quality to <a href="https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/">modernize infrastructure</a></li>
<li>Streamlining workflows and reducing manual chart review</li>
<li>Building sustainable digital quality capabilities</li>
</ul>
<h3>Data Quality Automation</h3>
<ul>
<li>Automated data quality checks and pattern recognition</li>
<li>Feeding results into HEDIS® audits and analytics</li>
<li>Continuous improvement processes</li>
</ul>
<h3>Alignment with CMS Digital Quality Vision</h3>
<ul>
<li>How NCQA's roadmap aligns with federal interoperability goals</li>
<li>Automated, real-time quality measurement</li>
<li>Preparing for broader digital quality adoption</li>
</ul>
<h3>Market Signals and Strategy</h3>
<ul>
<li>Implications for payer data strategy</li>
<li>Phasing out hybrid methods</li>
<li>Preparing for digital-only reporting</li>
</ul>
<hr>
<h2>Quick Reference</h2>
<h3>Essential Links</h3>

Resource | What You'll Find
-- | --
[HEDIS® Digital Quality Measures](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/) | Official overview of dQMs and packaging model
[HEDIS® & Future of HEDIS®](https://www.ncqa.org/hedis/the-future-of-hedis/) | HEDIS® evolution and digital roadmap
[Digital Quality Measures Overview](https://www.ncqa.org/resources/digital-quality-measures-overview/) | Definition and scope of digital quality
[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf) (PDF) | Eligibility, FHIR requirements, implementation
[Digital Quality Transition](https://www.ncqa.org/digital-quality-transition/) | Program for integrating digital HEDIS®
[Digital HEDIS® Reporting Guidance](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/) | Timelines and reporting expectations
[Improving Data Quality in Digital World](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/) | Automated data quality assessment

<hr>
<h2>CQL Resources for HEDIS® Implementers</h2>
<h3>Understanding CQL in HEDIS® Context</h3>
<p>HEDIS® digital measures use CQL to express clinical logic. As a HEDIS® implementer, you need to:</p>
<p><strong>Read CQL Logic:</strong></p>
<ul>
<li>Understand what data elements are being queried</li>
<li>Follow the logic flow in measure definitions</li>
<li>Identify data requirements for your system</li>
</ul>
<p><strong>Key CQL Concepts for HEDIS®:</strong></p>
<ul>
<li>Retrieving clinical and administrative data</li>
<li>Date/time calculations for measurement periods</li>
<li>Value set membership checks</li>
<li>Population criteria (initial population, denominator, numerator, exclusions)</li>
</ul>
<p><strong>Start Here:</strong></p>
<ol>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Getting-Started-with-Clinical-Quality-Language">Getting Started Guide</a> - Choose "CQL User Path"</li>
<li><a href="https://www.ncqa.org/resources/intro-to-cql/">Introduction to CQL</a></li>
<li><a href="https://www.ncqa.org/resources/clinical-quality-language-and-cql-engines-the-basics/">CQL and CQL Engines: The Basics</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf">CQL Cheat Sheet</a></li>
<li><a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples">Cooking with CQL Examples</a></li>
</ol>
<h3>Working with HEDIS® FHIR Data</h3>
<p><strong>Data Preparation:</strong></p>
<ul>
<li>Map your source data to FHIR resources</li>
<li>Follow HEDIS® Core FHIR IG requirements</li>
<li>Validate FHIR data quality before measure execution</li>
</ul>
<p><strong>Common FHIR Resources in HEDIS®:</strong></p>
<ul>
<li>Patient</li>
<li>Encounter</li>
<li>Condition</li>
<li>Procedure</li>
<li>Observation</li>
<li>MedicationRequest</li>
<li>Coverage</li>
</ul>
<p><strong>Resources:</strong></p>
<ul>
<li><a href="https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf">DCS Customer Handbook</a> - Section on FHIR requirements</li>
<li><a href="https://www.ncqa.org/resources/hedis-ig-resource-page/">HEDIS® Implementation Guide Overview</a></li>
<li><a href="https://www.ncqa.org/hedis-core-implementation-guide-request/">HEDIS® Core IG Request Form</a></li>
<li><a href="https://www.ncqa.org/resources/fundamentals-of-fhir-in-hedis-with-firely/">Fundamentals of FHIR in HEDIS®</a></li>
<li><a href="http://hl7.org/fhir/us/core/">US Core Implementation Guide</a></li>
</ul>
<hr>
<h2>Community &amp; Support</h2>
<h3>Get Help</h3>
<ul>
<li><strong>NCQA Support:</strong> Contact through your DCS customer relationship</li>
<li><strong>CQL Questions:</strong> <a href="https://chat.fhir.org/#narrow/stream/179220-cql">chat.fhir.org #cql</a></li>
<li><strong>FHIR Questions:</strong> <a href="https://chat.fhir.org/#narrow/stream/179166-implementers">chat.fhir.org #implementers</a></li>
</ul>
<h3>Stay Connected</h3>
<ul>
<li><strong>NCQA Updates:</strong> <a href="https://www.ncqa.org/digital-quality-transition/">Digital Quality Transition page</a></li>
<li><strong>Webinars:</strong> <a href="https://www.ncqa.org/videos/">NCQA Videos</a></li>
<li><strong>Community:</strong> <a href="https://www.ncqa.org/ncqa-digital-hedis-directory/">NCQA Digital HEDIS® Directory</a></li>
</ul>
<hr>
<h2>Related Hubs</h2>
<p>Depending on your role, you may also find these hubs useful:</p>
<ul>
<li><strong><a href="https://github.com/cqframework/cql-wiki/wiki/Clinical-Data-Solution-Implementers">Clinical Data Solution Implementers</a></strong> - For understanding CQL in implementation guides</li>
<li><strong><a href="https://github.com/cqframework/cql-wiki/wiki/Measure-Developer-Hub">Measure Developer Hub</a></strong> - For authoring quality measures</li>
<li><strong><a href="https://github.com/cqframework/cql-wiki/wiki/Engine-Developer-Hub">Engine Developer Hub</a></strong> - For authoring quality measures</li>
<li><strong><a href="https://github.com/cqframework/cql-wiki/wiki/Getting-Started-with-Clinical-Quality-Language">Getting Started</a></strong> - For CQL basics</li>
</ul>
<hr>
<p><a href="https://github.com/cqframework/cql-wiki/wiki">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 Digital HEDIS® Hub

