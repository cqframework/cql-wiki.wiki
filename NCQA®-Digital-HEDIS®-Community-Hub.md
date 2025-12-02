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
HEDIS® Digital Quality Measures | Official overview of dQMs and packaging model
HEDIS® & Future of HEDIS® | HEDIS® evolution and digital roadmap
Digital Quality Measures Overview | Definition and scope of digital quality
DCS Customer Handbook (PDF) | Eligibility, FHIR requirements, implementation
Digital Quality Transition | Program for integrating digital HEDIS®
Digital HEDIS® Reporting Guidance | Timelines and reporting expectations
Data Quality in Digital World | Automated data quality assessment
Getting Started with dQMs | Practical guide to modernizing measurement
NCQA Digital HEDIS® Directory | Organizations implementing digital HEDIS®
Understanding Digital HEDIS® | Key terms and concepts explained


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
<li><a href="https://claude.ai/chat/Getting-Started">Getting Started Guide</a> - Choose "CQL User Path"</li>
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
<li><strong><a href="https://claude.ai/chat/CQL-User-Hub">CQL User Hub</a></strong> - For understanding CQL in implementation guides</li>
<li><strong><a href="https://claude.ai/chat/Measure-Developer-Hub">Measure Developer Hub</a></strong> - For authoring quality measures</li>
<li><strong><a href="https://claude.ai/chat/Getting-Started">Getting Started</a></strong> - For CQL basics</li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/Home">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 Digital HEDIS® Hub

Welcome to the Digital HEDIS® community hub. This page orients implementers, plans, vendors, and partners to key concepts, timelines, and resources for NCQA's digital quality transition.

---

## Getting Started

### New to Digital HEDIS®?

Digital HEDIS® refers to HEDIS® measures delivered as digital quality measures (dQMs), with official CQL/FHIR logic and artifacts available through NCQA's Digital Content Services (DCS).

**Your roadmap:**

1. **Understand digital quality basics**
   - Read [[NCQA's overview of digital quality measures](https://www.ncqa.org/resources/digital-quality-measures-overview/)](https://www.ncqa.org/resources/digital-quality-measures-overview/)
   - Review [[HEDIS® and Future of HEDIS®](https://www.ncqa.org/hedis/)](https://www.ncqa.org/hedis/) pages for context on the digital roadmap

2. **Grasp what "digital HEDIS®" includes**
   - Learn how NCQA packages [[dQMs with CQL/FHIR](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)
   - Review [[Digital Quality Transition guidance](https://www.ncqa.org/digital-quality-transition/)](https://www.ncqa.org/digital-quality-transition/) for timelines and expectations

3. **Explore Digital Content Services (DCS)**
   - Review the [[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf) for FHIR requirements and implementation phases
   - Check [[DCS marketing guidelines](https://wpcdn.ncqa.org/www-prod/Digital-Content-Services-Marketing-Guidelines-April-2025.pdf)](https://wpcdn.ncqa.org/www-prod/Digital-Content-Services-Marketing-Guidelines-April-2025.pdf) for product references

4. **Watch key overview sessions**
   - [[Digital Quality Transition Update](https://www.ncqa.org/videos/digital-quality-transition-update-may-2025/)](https://www.ncqa.org/videos/digital-quality-transition-update-may-2025/)
   - [[DCS Overview](https://www.ncqa.org/videos/digital-content-services-an-overview-for-measure-certification-customers/)](https://www.ncqa.org/videos/digital-content-services-an-overview-for-measure-certification-customers/)
   - [[Digital Measure Execution Demo](https://www.ncqa.org/videos/ncqa-digital-measure-execution-demo/)](https://www.ncqa.org/videos/ncqa-digital-measure-execution-demo/)

5. **Connect with the broader ecosystem**
   - Explore the [[NCQA Digital HEDIS® Directory](https://www.ncqa.org/ncqa-digital-hedis-directory/)](https://www.ncqa.org/ncqa-digital-hedis-directory/) for active implementers
   - Review partner content like [[Smile Digital Health blogs](https://www.smiledigitalhealth.com/our-blog/understanding-the-shift-to-digital-hedis-key-terms-and-concepts)](https://www.smiledigitalhealth.com/our-blog/understanding-the-shift-to-digital-hedis-key-terms-and-concepts)

---

## Your First Digital HEDIS® Implementation

A typical digital HEDIS® implementation follows this pattern:

```
Digital HEDIS® Starter Concept:

1. Select one or two dQMs from your NCQA license
2. Confirm your FHIR data layer meets HEDIS® Core FHIR IG requirements
3. Stand up DCS application in non-production environment
4. Execute test runs against synthetic or sampled data
5. Compare digital results with traditional rates
6. Document data gaps and mapping issues
7. Plan for scaled rollout
```

For detailed implementation steps, see the [[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf) and [[Path to Digital HEDIS®](https://www.ncqa.org/programs/data-and-information-technology/digital-content-services/the-path-to-digital-hedis/)](https://www.ncqa.org/programs/data-and-information-technology/digital-content-services/the-path-to-digital-hedis/).

---

## Core Topics

### 📝 Digital HEDIS® Fundamentals

**What are HEDIS® dQMs?**
- [[Digital quality measures](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/) delivered as self-contained packages
- Include narrative specifications and official CQL/FHIR logic
- Designed to reduce interpretation burden and increase consistency

**Why FHIR + CQL?**
- Aligns with [[interoperability standards](https://www.ncqa.org/resources/digital-quality-measures-overview/)](https://www.ncqa.org/resources/digital-quality-measures-overview/)
- Enables quality logic to run directly on standardized digital data
- Supports real-time or near real-time measurement

**Roadmap and Timeline**
- Multi-year transition with [[HEDIS® becoming fully digital](https://www.ncqa.org/hedis/the-future-of-hedis/)](https://www.ncqa.org/hedis/the-future-of-hedis/) by approximately 2030
- Hybrid methods phasing out
- More measures moving to ECDS and digital-only reporting

### ✍️ Operational & Governance

**Reporting Requirements:**
- Relationship between traditional and [[parallel digital reporting](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)
- Digital HEDIS® interaction with audits and validation
- Certification expectations for CQL engine platforms

**Data Quality:**
- [[Automated data quality assessment](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/)](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/) requirements
- Integration with HEDIS® audits
- Building trust in digital data

### 📐 Technical Architecture & Data

**FHIR Requirements:**
- HEDIS® Core FHIR IG requirements per [[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)
- Producing, staging, and validating FHIR data
- Mapping from source systems (claims, clinical, ECDS, HIE)

**CQL Integration:**
- Understanding CQL logic in HEDIS® measures
- CQL engine selection and configuration
- Testing CQL execution with your data
- [[Introduction to CQL for HEDIS®](https://www.ncqa.org/resources/intro-to-cql/)](https://www.ncqa.org/resources/intro-to-cql/)

### 🧪 Testing & Validation

**Implementation Testing:**
- Test executions and [[parallel reporting](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)
- Extended environments for validation
- Automated data quality checks

**Certification:**
- [[Digital measure implementation certification](https://www.ncqa.org/digital-quality-transition/)](https://www.ncqa.org/digital-quality-transition/)
- Differences from traditional measure certification
- Validation touchpoints with NCQA

---

## Advanced Topics

### Digital Strategy and Data Modernization
- Using digital quality to [[modernize infrastructure](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/)](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/)
- Streamlining workflows and reducing manual chart review
- Building sustainable digital quality capabilities

### Data Quality Automation
- Automated data quality checks and pattern recognition
- Feeding results into HEDIS® audits and analytics
- Continuous improvement processes

### Alignment with CMS Digital Quality Vision
- How NCQA's roadmap aligns with federal interoperability goals
- Automated, real-time quality measurement
- Preparing for broader digital quality adoption

### Market Signals and Strategy
- Implications for payer data strategy
- Phasing out hybrid methods
- Preparing for digital-only reporting

---

## Quick Reference

### Essential Links

| Resource | What You'll Find |
|:---|:---|
| **[[HEDIS® Digital Quality Measures](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)** | Official overview of dQMs and packaging model |
| **[[HEDIS® & Future of HEDIS®](https://www.ncqa.org/hedis/the-future-of-hedis/)](https://www.ncqa.org/hedis/the-future-of-hedis/)** | HEDIS® evolution and digital roadmap |
| **[[Digital Quality Measures Overview](https://www.ncqa.org/resources/digital-quality-measures-overview/)](https://www.ncqa.org/resources/digital-quality-measures-overview/)** | Definition and scope of digital quality |
| **[[DCS Customer Handbook (PDF)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)** | Eligibility, FHIR requirements, implementation |
| **[[Digital Quality Transition](https://www.ncqa.org/digital-quality-transition/)](https://www.ncqa.org/digital-quality-transition/)** | Program for integrating digital HEDIS® |
| **[[Digital HEDIS® Reporting Guidance](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)** | Timelines and reporting expectations |
| **[[Data Quality in Digital World](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/)](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/)** | Automated data quality assessment |
| **[[Getting Started with dQMs](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/)](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/)** | Practical guide to modernizing measurement |
| **[[NCQA Digital HEDIS® Directory](https://www.ncqa.org/ncqa-digital-hedis-directory/)](https://www.ncqa.org/ncqa-digital-hedis-directory/)** | Organizations implementing digital HEDIS® |
| **[[Understanding Digital HEDIS®](https://www.smiledigitalhealth.com/our-blog/understanding-the-shift-to-digital-hedis-key-terms-and-concepts)](https://www.smiledigitalhealth.com/our-blog/understanding-the-shift-to-digital-hedis-key-terms-and-concepts)** | Key terms and concepts explained |

---

## Learning Paths

### Beginner Track - Understanding Digital HEDIS®

**Goal:** Learn what digital HEDIS® is and why it matters

| Step | Resources |
|:---:|:---|
| **1** | Read [[HEDIS® overview](https://www.ncqa.org/hedis/)](https://www.ncqa.org/hedis/) and [[Future of HEDIS®](https://www.ncqa.org/hedis/the-future-of-hedis/)](https://www.ncqa.org/hedis/the-future-of-hedis/) |
| **2** | Review [[Digital Quality Measures page](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/)](https://www.ncqa.org/hedis/the-future-of-hedis/digital-measures/) |
| **3** | Watch [[Digital Quality Transition Update](https://www.ncqa.org/videos/digital-quality-transition-update-may-2025/)](https://www.ncqa.org/videos/digital-quality-transition-update-may-2025/) |
| **4** | Read [[Practical Guide to Getting Started](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/)](https://www.ncqa.org/blog/a-practical-guide-to-getting-started-with-digital-quality-measures/) |

### Implementer Track - DCS + FHIR/CQL

**Goal:** Prepare for technical implementation of digital HEDIS®

| Step | Resources |
|:---:|:---|
| **1** | Review [[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf) |
| **2** | Watch [[DCS Overview](https://www.ncqa.org/videos/digital-content-services-an-overview-for-measure-certification-customers/)](https://www.ncqa.org/videos/digital-content-services-an-overview-for-measure-certification-customers/) and [[Execution Demo](https://www.ncqa.org/videos/ncqa-digital-measure-execution-demo/)](https://www.ncqa.org/videos/ncqa-digital-measure-execution-demo/) |
| **3** | Read [[Digital HEDIS® Reporting Guidance](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/)](https://www.ncqa.org/blog/ncqa-shares-new-guidance-for-digital-hedis-reporting/) and [[Data Quality blog](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/)](https://www.ncqa.org/blog/improving-hedis-data-quality-in-a-digital-world/) |
| **4** | Review [[CQL Basics for Users](https://claude.ai/chat/Getting-Started#-cql-user-path)](Getting-Started#-cql-user-path) |
| **5** | Explore [[NCQA Digital HEDIS® Directory](https://www.ncqa.org/ncqa-digital-hedis-directory/)](https://www.ncqa.org/ncqa-digital-hedis-directory/) for implementation examples |

### CQL Developer Track - Working with HEDIS® Logic

**Goal:** Understand and work with CQL in HEDIS® measures

| Step | Resources |
|:---:|:---|
| **1** | Complete [[Getting Started - CQL User Path](https://claude.ai/chat/Getting-Started#-cql-user-path)](Getting-Started#-cql-user-path) |
| **2** | Review [[NCQA HEDIS® IG](https://build.fhir.org/ig/ncqa/hedis-ig/)](https://build.fhir.org/ig/ncqa/hedis-ig/) for FHIR/CQL patterns |
| **3** | Study HEDIS® measure CQL examples in DCS |
| **4** | Learn [[CQL Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns) |
| **5** | Join [[CQL community chat](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql) |

---

## CQL Resources for HEDIS® Implementers

### Understanding CQL in HEDIS® Context

HEDIS® digital measures use CQL to express clinical logic. As a HEDIS® implementer, you need to:

**Read CQL Logic:**
- Understand what data elements are being queried
- Follow the logic flow in measure definitions
- Identify data requirements for your system

**Key CQL Concepts for HEDIS®:**
- Retrieving clinical and administrative data
- Date/time calculations for measurement periods
- Value set membership checks
- Population criteria (initial population, denominator, numerator, exclusions)

**Start Here:**
1. [[Getting Started Guide](https://claude.ai/chat/Getting-Started)](Getting-Started) - Choose "CQL User Path"
2. [[Introduction to CQL](https://www.ncqa.org/resources/intro-to-cql/)](https://www.ncqa.org/resources/intro-to-cql/)
3. [[CQL and CQL Engines: The Basics](https://www.ncqa.org/resources/clinical-quality-language-and-cql-engines-the-basics/)](https://www.ncqa.org/resources/clinical-quality-language-and-cql-engines-the-basics/)
4. [[CQL Cheat Sheet](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf)
5. [[Cooking with CQL Examples](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)

### Working with HEDIS® FHIR Data

**Data Preparation:**
- Map your source data to FHIR resources
- Follow HEDIS® Core FHIR IG requirements
- Validate FHIR data quality before measure execution

**Common FHIR Resources in HEDIS®:**
- Patient
- Encounter
- Condition
- Procedure
- Observation
- MedicationRequest
- Coverage

**Resources:**
- [[DCS Customer Handbook](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf)](https://wpcdn.ncqa.org/www-prod/NCQA1289-0425-Digital-Content-Services-Customer-Handbook.pdf) - Section on FHIR requirements
- [[HEDIS® Implementation Guide Overview](https://www.ncqa.org/resources/hedis-ig-resource-page/)](https://www.ncqa.org/resources/hedis-ig-resource-page/)
- [[HEDIS® Core IG Request Form](https://www.ncqa.org/hedis-core-implementation-guide-request/)](https://www.ncqa.org/hedis-core-implementation-guide-request/)
- [[Fundamentals of FHIR in HEDIS®](https://www.ncqa.org/resources/fundamentals-of-fhir-in-hedis-with-firely/)](https://www.ncqa.org/resources/fundamentals-of-fhir-in-hedis-with-firely/)
- [[US Core Implementation Guide](http://hl7.org/fhir/us/core/)](http://hl7.org/fhir/us/core/)

---

## Community & Support

### Get Help

- **NCQA Support:** Contact through your DCS customer relationship
- **CQL Questions:** [[chat.fhir.org #cql](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
- **FHIR Questions:** [[chat.fhir.org #implementers](https://chat.fhir.org/#narrow/stream/179166-implementers)](https://chat.fhir.org/#narrow/stream/179166-implementers)

### Stay Connected

- **NCQA Updates:** [[Digital Quality Transition page](https://www.ncqa.org/digital-quality-transition/)](https://www.ncqa.org/digital-quality-transition/)
- **Webinars:** [[NCQA Videos](https://www.ncqa.org/videos/)](https://www.ncqa.org/videos/)
- **Community:** [[NCQA Digital HEDIS® Directory](https://www.ncqa.org/ncqa-digital-hedis-directory/)](https://www.ncqa.org/ncqa-digital-hedis-directory/)

---

## Related Hubs

Depending on your role, you may also find these hubs useful:

- **[[CQL User Hub](https://claude.ai/chat/CQL-User-Hub)](CQL-User-Hub)** - For understanding CQL in implementation guides
- **[[Measure Developer Hub](https://claude.ai/chat/Measure-Developer-Hub)](Measure-Developer-Hub)** - For authoring quality measures
- **[[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)** - For CQL basics

---

[[← Back to Home](https://claude.ai/chat/Home)](Home)