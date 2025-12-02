<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Using CQL with Terminology Servers</h1>
<p>A quick reference for working with terminology servers in Clinical Quality Language.</p>
<hr>
<h2>What You Need to Know</h2>
<p>CQL quality measures rely on <strong>value sets</strong> (collections of codes like ICD-10, SNOMED, LOINC) to define clinical concepts. Terminology services provide access to these value sets at runtime.</p>
<h3>Common Terminology Servers</h3>

Terminology Server | Best For | Key Code Systems
-- | -- | --
VSAC (NLM) | US quality measures, eCQMs, HEDIS® | CMS/NCQA value sets, SNOMED CT, LOINC, ICD-10, RxNorm
Snowstorm (SNOMED Intl) | SNOMED CT hosting and FHIR API | SNOMED CT, ICD-10, LOINC via FHIR
Ontoserver (CSIRO) | Enterprise terminology management | SNOMED CT, LOINC, national extensions
HAPI FHIR JPA Server | Open source, self-hosted | Any FHIR CodeSystem/ValueSet you load


<hr>
<h2>Common Tasks</h2>
<h3>1. Access a Value Set via FHIR API</h3>
<p><strong>Get value set definition:</strong></p>
<pre><code>GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]
</code></pre>
<p><strong>Get expanded value set (all codes):</strong></p>
<pre><code>GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]/$expand
</code></pre>
<p><strong>Authentication:</strong> Use your UMLS API key with Basic Auth</p>
<h3>2. Declare Value Sets in CQL</h3>
<pre><code class="language-cql">valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
valueset "HbA1c Laboratory Test": '2.16.840.1.113883.3.464.1003.198.12.1013'
</code></pre>
<h3>3. Use Value Sets in CQL Logic</h3>
<pre><code class="language-cql">define "Has Diabetes":
  exists([Condition: "Diabetes"])

define "Recent HbA1c":
  [Observation: "HbA1c Laboratory Test"] O
    where O.issued during "Measurement Period"
</code></pre>
<hr>
<h2>Testing Tools</h2>
<p><strong><a href="https://www.antvaset.com/cql-testing-tool">CQL Testing Tool</a></strong> - Online tool that can expand value sets using VSAC while testing CQL</p>
<hr>
<h2>Terminology Server Options</h2>
<h3>For US Quality Measurement</h3>
<p><strong>VSAC (Value Set Authority Center)</strong> - National Library of Medicine</p>
<ul>
<li><strong>Best for:</strong> CMS eCQMs, HEDIS®, US quality measures</li>
<li><strong>Access:</strong> https://vsac.nlm.nih.gov/ (requires free UMLS license)</li>
<li><strong>API:</strong> https://cts.nlm.nih.gov/fhir/</li>
<li><strong>Contains:</strong> Official CMS and NCQA value sets with SNOMED CT, LOINC, ICD-10, RxNorm, CPT</li>
</ul>
<h3>Open Source / Self-Hosted Options</h3>
<p><strong>Snowstorm</strong> - SNOMED International</p>
<ul>
<li><strong>Best for:</strong> SNOMED CT hosting with FHIR API</li>
<li><strong>Download:</strong> https://github.com/IHTSDO/snowstorm</li>
<li><strong>Supports:</strong> SNOMED CT, ICD-10, LOINC via FHIR terminology module</li>
<li><strong>Docs:</strong> <a href="https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md">FHIR API Usage Guide</a></li>
</ul>
<p><strong>Snowstorm X</strong> - FHIR-focused fork</p>
<ul>
<li><strong>Best for:</strong> SNOMED IPS (International Patient Summary) terminology</li>
<li><strong>Download:</strong> https://github.com/IHTSDO/snowstorm-x</li>
<li><strong>Docs:</strong> <a href="https://docs.snomed.org/implementation-guides/snomed-ips-terminology-implementation-guide/3-using-a-terminology-server">SNOMED IPS Implementation Guide</a></li>
</ul>
<p><strong>HAPI FHIR JPA Server</strong> - Open source</p>
<ul>
<li><strong>Best for:</strong> Loading custom terminology, flexible self-hosted solution</li>
<li><strong>Download:</strong> https://github.com/hapifhir/hapi-fhir-jpaserver-starter</li>
<li><strong>Supports:</strong> Any FHIR CodeSystem/ValueSet/ConceptMap you upload</li>
<li><strong>Docs:</strong> <a href="https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html">Terminology Module Documentation</a></li>
</ul>
<h3>Enterprise Solutions</h3>
<p><strong>Ontoserver</strong> - CSIRO</p>
<ul>
<li><strong>Best for:</strong> Enterprise terminology management with syndication</li>
<li><strong>Info:</strong> https://www.ontoserver.csiro.au/</li>
<li><strong>Supports:</strong> SNOMED CT (multiple editions), LOINC, national extensions</li>
<li><strong>Docs:</strong> <a href="https://www.ontoserver.csiro.au/docs/5/">Docker Setup &amp; API</a></li>
</ul>
<p><strong>Canada Health Infoway Terminology Server</strong> (Ontoserver-based)</p>
<ul>
<li><strong>Best for:</strong> Canadian implementations</li>
<li><strong>Access:</strong> https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/terminology-server</li>
<li><strong>Supports:</strong> SNOMED CT CA, pCLOCD (LOINC Canada), CCDD</li>
<li><strong>Docs:</strong> <a href="https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api">FHIR API Documentation</a></li>
</ul>
<hr>
<h2>Where to Get Help</h2>
<p><strong>Questions about terminology in CQL?</strong></p>
<ul>
<li>💬 <a href="https://chat.fhir.org/#narrow/stream/179220-cql">CQL Zulip Chat</a></li>
<li>📧 VSAC Support: https://www.nlm.nih.gov/vsac/support/index.html</li>
<li>📚 <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki">CQL Formatting &amp; Usage Wiki</a></li>
</ul>
<hr>
<h2>Related Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/Getting-Started">Getting Started Guide</a> - New to CQL</li>
<li><a href="https://claude.ai/chat/Measure-Developer-Hub">Measure Developer Hub</a> - Authoring quality measures</li>
<li><a href="https://claude.ai/chat/Engine-Developer-Hub">Engine Developer Hub</a> - Implementing CQL engines</li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/Home">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Using CQL with Terminology Services

A quick reference for working with terminology services in Clinical Quality Language.

---

## What You Need to Know

CQL quality measures rely on **value sets** (collections of codes like ICD-10, SNOMED, LOINC) to define clinical concepts. Terminology services provide access to these value sets at runtime.

### Common Terminology Servers

| Terminology Server | Best For | Key Code Systems |
|:---|:---|:---|
| **[[VSAC](https://vsac.nlm.nih.gov/)](https://vsac.nlm.nih.gov/)** (NLM) | US quality measures, eCQMs, HEDIS® | CMS/NCQA value sets, SNOMED CT, LOINC, ICD-10, RxNorm |
| **[[Snowstorm](https://github.com/IHTSDO/snowstorm)](https://github.com/IHTSDO/snowstorm)** (SNOMED Intl) | SNOMED CT hosting and FHIR API | SNOMED CT, ICD-10, LOINC via FHIR |
| **[[Ontoserver](https://www.ontoserver.csiro.au/)](https://www.ontoserver.csiro.au/)** (CSIRO) | Enterprise terminology management | SNOMED CT, LOINC, national extensions |
| **[[HAPI FHIR JPA Server](https://hapifhir.io/)](https://hapifhir.io/)** | Open source, self-hosted | Any FHIR CodeSystem/ValueSet you load |

**Most common for US quality measurement:** VSAC - requires free UMLS license

---

## Getting Access to VSAC

**Required:** Free UMLS (Unified Medical Language System) license
- **Sign up:** https://uts.nlm.nih.gov/uts/signup-login
- **Get API Key:** After login, go to "My Profile" to generate your API key
- **Use:** Required to access VSAC value sets via API or web interface

---

## Key Resources

### Official Documentation

| Resource | What It Covers |
|:---|:---|
| **[[FHIR Terminology Service for VSAC](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)** | REST API documentation for accessing VSAC |
| **[[CQL Terminology in CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)** | How to declare and use terminology in CQL |
| **[[CQL Spec: Author's Guide](https://cql.hl7.org/02-authorsguide.html#terminology)](https://cql.hl7.org/02-authorsguide.html#terminology)** | Official CQL terminology syntax |

### Tutorials & Examples

| Resource | Format | Description |
|:---|:---:|:---|
| **[[Cooking with CQL - Terminology Session](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)** | Written | Community examples and Q&A |
| **[[FHIR 101: CQL and FHIR for eCQMs](https://ecqi.healthit.gov/sites/default/files/FHIR-101-Cooking-with-CQL-508.pdf)](https://ecqi.healthit.gov/sites/default/files/FHIR-101-Cooking-with-CQL-508.pdf)** | PDF/Slides | CMS tutorial on terminology with CQL |
| **[[US Core Terminology Guide](https://www.hl7.org/fhir/us/core/terminology.html)](https://www.hl7.org/fhir/us/core/terminology.html)** | Web | How to access VSAC value sets via FHIR |

---

## Common Tasks

### 1. Access a Value Set via FHIR API

**Get value set definition:**
```
GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]
```

**Get expanded value set (all codes):**
```
GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]/$expand
```

**Authentication:** Use your UMLS API key with Basic Auth

### 2. Declare Value Sets in CQL

```cql
valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
valueset "HbA1c Laboratory Test": '2.16.840.1.113883.3.464.1003.198.12.1013'
```

### 3. Use Value Sets in CQL Logic

```cql
define "Has Diabetes":
  exists([Condition: "Diabetes"])

define "Recent HbA1c":
  [Observation: "HbA1c Laboratory Test"] O
    where O.issued during "Measurement Period"
```

---

## Testing Tools

**TBD Coming Soon

---

## Terminology Server Options

### For US Quality Measurement

**VSAC (Value Set Authority Center)** - National Library of Medicine
- **Best for:** CMS eCQMs, HEDIS®, US quality measures
- **Access:** https://vsac.nlm.nih.gov/ (requires free UMLS license)
- **API:** https://cts.nlm.nih.gov/fhir/
- **Contains:** Official CMS and NCQA value sets with SNOMED CT, LOINC, ICD-10, RxNorm, CPT

### Open Source / Self-Hosted Options

**Snowstorm** - SNOMED International
- **Best for:** SNOMED CT hosting with FHIR API
- **Download:** https://github.com/IHTSDO/snowstorm
- **Supports:** SNOMED CT, ICD-10, LOINC via FHIR terminology module
- **Docs:** [[FHIR API Usage Guide](https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md)](https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md)

**Snowstorm X** - FHIR-focused fork
- **Best for:** SNOMED IPS (International Patient Summary) terminology
- **Download:** https://github.com/IHTSDO/snowstorm-x
- **Docs:** [[SNOMED IPS Implementation Guide](https://docs.snomed.org/implementation-guides/snomed-ips-terminology-implementation-guide/3-using-a-terminology-server)](https://docs.snomed.org/implementation-guides/snomed-ips-terminology-implementation-guide/3-using-a-terminology-server)

**HAPI FHIR JPA Server** - Open source
- **Best for:** Loading custom terminology, flexible self-hosted solution
- **Download:** https://github.com/hapifhir/hapi-fhir-jpaserver-starter
- **Supports:** Any FHIR CodeSystem/ValueSet/ConceptMap you upload
- **Docs:** [[Terminology Module Documentation](https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html)](https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html)

### Enterprise Solutions

**Ontoserver** - CSIRO
- **Best for:** Enterprise terminology management with syndication
- **Info:** https://www.ontoserver.csiro.au/
- **Supports:** SNOMED CT (multiple editions), LOINC, national extensions
- **Docs:** [[Docker Setup & API](https://www.ontoserver.csiro.au/docs/5/)](https://www.ontoserver.csiro.au/docs/5/)

**Canada Health Infoway Terminology Server** (Ontoserver-based)
- **Best for:** Canadian implementations
- **Access:** https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/terminology-server
- **Supports:** SNOMED CT CA, pCLOCD (LOINC Canada), CCDD
- **Docs:** [[FHIR API Documentation](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)

---

## Where to Get Help

**Questions about terminology in CQL?**
- 💬 [[CQL Zulip Chat](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
- 📧 VSAC Support: https://www.nlm.nih.gov/vsac/support/index.html
- 📚 [[CQL Formatting & Usage Wiki](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)

---

## Related Pages

- [[Getting Started Guide](https://claude.ai/chat/Getting-Started)](Getting-Started) - New to CQL
- [[Measure Developer Hub](https://claude.ai/chat/Measure-Developer-Hub)](Measure-Developer-Hub) - Authoring quality measures
- [[Engine Developer Hub](https://claude.ai/chat/Engine-Developer-Hub)](Engine-Developer-Hub) - Implementing CQL engines

---

[[← Back to Home](https://claude.ai/chat/Home)](Home)