<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Using CQL with Terminology Services</h1>
<p>A quick reference for working with terminology services in Clinical Quality Language.</p>
<hr>
<h2>What You Need to Know</h2>
<p>CQL quality measures rely on <strong>value sets</strong> (collections of codes like ICD-10, SNOMED, LOINC) to define clinical concepts. Terminology services provide access to these value sets at runtime.</p>
<h3>Quick Comparison of Terminology Servers</h3>

Terminology Server | Best For | Key Code Systems | License/Cost
-- | -- | -- | --
VSAC (NLM) | US quality measures, eCQMs, HEDIS® | CMS/NCQA value sets, SNOMED CT, LOINC, ICD-10, RxNorm, CPT | Free (UMLS license required)
Snowstorm | SNOMED CT hosting with FHIR API | SNOMED CT + loadable FHIR resources (ICD, LOINC) | Open source
HAPI FHIR JPA Server | Custom terminology, flexible self-hosted | Any FHIR CodeSystem/ValueSet/ConceptMap | Open source
Ontoserver | Enterprise with syndication | SNOMED CT (multi-edition), LOINC, national extensions | Commercial
LinuxForHealth FHIR Server | IBM-backed open source option | Any FHIR-registered CodeSystem/ValueSet/ConceptMap | Open source
Smile CDR | Enterprise CDR with terminology | External vocabularies + remote delegation | Commercial


<hr>
<h2>Common Tasks</h2>
<h3>1. Access a Value Set via FHIR API</h3>
<p><strong>Get value set definition:</strong></p>
<pre><code class="language-bash">GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]
</code></pre>
<p><strong>Get expanded value set (all codes):</strong></p>
<pre><code class="language-bash">GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]/$expand
</code></pre>
<p><strong>Authentication:</strong> Use your UMLS API key with Basic Auth</p>
<p><strong>Example with curl:</strong></p>
<pre><code class="language-bash">curl -u apikey:YOUR_API_KEY \
  "https://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001/\$expand"
</code></pre>
<h3>2. Declare Value Sets in CQL</h3>
<pre><code class="language-cql">valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
valueset "HbA1c Laboratory Test": '2.16.840.1.113883.3.464.1003.198.12.1013'
</code></pre>
<p><strong>With version (recommended for production):</strong></p>
<pre><code class="language-cql">valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001' version '20230504'
</code></pre>
<h3>3. Use Value Sets in CQL Logic</h3>
<pre><code class="language-cql">define "Has Diabetes":
  exists([Condition: "Diabetes"])

define "Recent HbA1c":
  [Observation: "HbA1c Laboratory Test"] O
    where O.issued during "Measurement Period"
</code></pre>
<h3>4. Load Terminology into HAPI FHIR Server</h3>
<p><strong>Using hapi-fhir-cli:</strong></p>
<pre><code class="language-bash"># Download HAPI FHIR CLI
wget https://github.com/hapifhir/hapi-fhir/releases/latest/download/hapi-fhir-cli.jar

# Upload terminology (e.g., SNOMED CT)
java -jar hapi-fhir-cli.jar upload-terminology \
  -d r4 \
  -t http://localhost:8080/fhir \
  -u snomed
</code></pre>
<h3>5. Configure CQL Engine for Terminology Service</h3>
<p><strong>Example: Configure CQL execution engine</strong></p>
<pre><code class="language-json">{
  "terminologyService": {
    "endpoint": "https://cts.nlm.nih.gov/fhir",
    "auth": {
      "type": "basic",
      "username": "apikey",
      "password": "YOUR_UMLS_API_KEY"
    }
  }
}
</code></pre>
<p><strong>For local development:</strong></p>
<pre><code class="language-json">{
  "terminologyService": {
    "endpoint": "http://localhost:8080/fhir"
  }
}
</code></pre>
<h3>6. Test Value Set Expansion</h3>
<p><strong>Using FHIR REST directly:</strong></p>
<pre><code class="language-bash"># Test if value set exists
curl "http://localhost:8080/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001"

# Expand to see all codes
curl "http://localhost:8080/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001/\$expand"
</code></pre>
<h3>7. Remote Terminology Delegation (Smile CDR / HAPI)</h3>
<p><strong>Configure remote terminology server:</strong>
When you need to delegate terminology operations to an external server (e.g., VSAC) while maintaining local data:</p>
<pre><code class="language-json">{
  "remoteTerminologyServers": [
    {
      "id": "vsac",
      "url": "https://cts.nlm.nih.gov/fhir",
      "auth": "basic",
      "username": "apikey",
      "password": "YOUR_API_KEY"
    }
  ]
}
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
<li><strong>Supports:</strong> SNOMED CT as primary; can load other code systems (ICD, LOINC) via FHIR or batch tooling</li>
<li><strong>Docs:</strong>
<ul>
<li><a href="https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md">FHIR API Usage Guide</a></li>
<li><a href="https://tutorial.termx.org/en/snowstorm">Snowstorm Tutorial</a></li>
</ul>
</li>
<li><strong>Quick Start:</strong> <code>docker run -d -p 8080:8080 snomedinternational/snowstorm:latest</code></li>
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
<li><strong>Supports:</strong> Any FHIR CodeSystem/ValueSet/ConceptMap you upload (commonly SNOMED CT, LOINC, ICD-10, RxNorm, UCUM)</li>
<li><strong>Loading Terminology:</strong> Use <code>hapi-fhir-cli upload-terminology</code> command for bulk loading</li>
<li><strong>Docs:</strong> <a href="https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html">Terminology Module Documentation</a></li>
<li><strong>Quick Start:</strong> <code>docker run -p 8080:8080 hapiproject/hapi:latest</code></li>
</ul>
<h3>Enterprise Solutions</h3>
<p><strong>Ontoserver</strong> - CSIRO</p>
<ul>
<li><strong>Best for:</strong> Enterprise terminology management with syndication and content ingestion</li>
<li><strong>Info:</strong> https://www.ontoserver.csiro.au/</li>
<li><strong>Supports:</strong> SNOMED CT (multiple editions), LOINC, national extensions (e.g., pCLOCD, CCDD), custom terminologies via syndication</li>
<li><strong>Docs:</strong>
<ul>
<li><a href="https://www.ontoserver.csiro.au/docs/5/">Docker Setup &amp; API</a></li>
<li><a href="https://ontoserver-wp.csiro.au/technical-documentation/ontoserver-technical-documentation/syndication-and-content-ingestion/">Syndication &amp; Content Ingestion</a></li>
</ul>
</li>
<li><strong>Note:</strong> Commercial product with enterprise features</li>
</ul>
<p><strong>Canada Health Infoway Terminology Server</strong> (Ontoserver-based)</p>
<ul>
<li><strong>Best for:</strong> Canadian implementations</li>
<li><strong>Access:</strong> https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/terminology-server</li>
<li><strong>Supports:</strong> SNOMED CT Canada, pCLOCD (LOINC Canada), CCDD and other Canadian terminology artifacts as FHIR CodeSystem/ValueSet/ConceptMap</li>
<li><strong>Docs:</strong> <a href="https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api">FHIR API Documentation</a></li>
</ul>
<p><strong>LinuxForHealth FHIR Server</strong> (formerly IBM FHIR Server) - Open source</p>
<ul>
<li><strong>Best for:</strong> IBM-backed open source option with strong terminology support</li>
<li><strong>Download:</strong> https://github.com/LinuxForHealth/FHIR</li>
<li><strong>Supports:</strong> Any terminologies represented as FHIR CodeSystem/ValueSet/ConceptMap registered in its FHIR registry</li>
<li><strong>Deployment:</strong> Available as WAR, ZIP, container, or Helm chart</li>
<li><strong>Docs:</strong> <a href="https://linuxforhealth.github.io/FHIR/guides/FHIRTerminologyGuide/">FHIR Terminology Guide</a></li>
<li><strong>Note:</strong> Includes standard clinical, lab, and medication code systems in examples</li>
</ul>
<p><strong>Smile CDR</strong> - Commercial with terminology module</p>
<ul>
<li><strong>Best for:</strong> Enterprise CDR with integrated terminology capabilities</li>
<li><strong>Info:</strong> https://smilecdr.com</li>
<li><strong>Supports:</strong> External vocabularies (SNOMED CT, LOINC, etc.) loaded via <code>upload-terminology</code>; can delegate to remote terminology servers</li>
<li><strong>Docs:</strong>
<ul>
<li><a href="https://smilecdr.com/docs/terminology/introduction.html">Terminology Features Overview</a></li>
<li><a href="https://smilecdr.com/docs/smileutil/upload_terminology.html">Loading Vocabularies</a></li>
<li><a href="https://smilecdr.com/docs/validation_and_conformance/remote_terminology_services.html">Remote Terminology Services</a></li>
</ul>
</li>
<li><strong>Note:</strong> Commercial product; trial available from vendor</li>
</ul>
<hr>
<h2>Choosing a Terminology Server</h2>
<h3>Decision Guide</h3>
<p><strong>Working on US quality measures (eCQMs, HEDIS®)?</strong>
→ <strong>VSAC</strong> is required. Get UMLS license immediately.</p>
<p><strong>Need to self-host for development/testing?</strong>
→ Start with <strong>HAPI FHIR JPA Server</strong> (easiest) or <strong>Snowstorm</strong> (if SNOMED-focused)</p>
<p><strong>Building enterprise/production system?</strong>
→ Consider <strong>Ontoserver</strong> or <strong>Smile CDR</strong> for commercial support</p>
<p><strong>Need Canadian terminologies?</strong>
→ Use <strong>Canada Health Infoway Terminology Server</strong></p>
<p><strong>Working with IBM ecosystem?</strong>
→ Explore <strong>LinuxForHealth FHIR Server</strong></p>
<h3>Key Considerations</h3>
<ol>
<li><strong>Code System Coverage</strong>: Does it include the terminologies you need (SNOMED CT, LOINC, ICD-10, RxNorm)?</li>
<li><strong>Deployment Model</strong>: Cloud-hosted vs self-hosted vs hybrid</li>
<li><strong>License Requirements</strong>: UMLS license needed? Commercial licensing?</li>
<li><strong>Support &amp; Maintenance</strong>: Open source community vs vendor support</li>
<li><strong>Integration</strong>: FHIR API compliance, remote delegation capability</li>
<li><strong>Scale</strong>: Development/testing vs production load requirements</li>
</ol>
<hr>
<h2>Common Issues &amp; Troubleshooting</h2>
<h3>Value Set Expansion Fails</h3>
<p><strong>Symptom:</strong> CQL engine can't expand value sets</p>
<ul>
<li>✅ Check terminology server is accessible from CQL engine</li>
<li>✅ Verify API authentication (UMLS API key for VSAC)</li>
<li>✅ Confirm value set OID format: <code>2.16.840.1.113883...</code></li>
<li>✅ Check value set exists in terminology server</li>
</ul>
<h3>Authentication Errors with VSAC</h3>
<p><strong>Symptom:</strong> 401 Unauthorized responses</p>
<ul>
<li>✅ Regenerate API key in UMLS profile</li>
<li>✅ Use Basic Auth format: <code>apikey:YOUR_API_KEY</code></li>
<li>✅ Verify UMLS license is active and approved</li>
</ul>
<h3>Terminology Not Found</h3>
<p><strong>Symptom:</strong> CodeSystem or ValueSet returns 404</p>
<ul>
<li>✅ HAPI/Snowstorm: Load terminology first using upload commands</li>
<li>✅ VSAC: Verify value set published and not retired</li>
<li>✅ Check correct terminology server endpoint in CQL engine config</li>
</ul>
<h3>Performance Issues</h3>
<p><strong>Symptom:</strong> Slow value set expansion</p>
<ul>
<li>✅ Enable caching in CQL engine configuration</li>
<li>✅ Pre-load/pre-expand commonly used value sets</li>
<li>✅ Consider local terminology server vs remote VSAC calls</li>
<li>✅ Use appropriate terminology server for scale (enterprise vs dev)</li>
</ul>
<h3>Version Mismatches</h3>
<p><strong>Symptom:</strong> Different code counts than expected</p>
<ul>
<li>✅ Verify value set version in CQL matches terminology server version</li>
<li>✅ VSAC: Check if using latest published version</li>
<li>✅ Consider version-specific value set references</li>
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
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Getting-Started-with-Clinical-Quality-Language">Getting Started Guide</a> - New to CQL</li>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Measure-Developer-Hub">Measure Developer Hub</a> - Authoring quality measures</li>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Engine-Developer-Hub">Engine Developer Hub</a> - Implementing CQL engines</li>
</ul>
<hr>
<p><a href="https://github.com/cqframework/cql-wiki/wiki">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Using CQL with Terminology Services

A quick reference for working with terminology services in Clinical Quality Language.

---

## What You Need to Know

CQL quality measures rely on **value sets** (collections of codes like ICD-10, SNOMED, LOINC) to define clinical concepts. Terminology services provide access to these value sets at runtime.

### Quick Comparison of Terminology Servers

| Terminology Server | Best For | Key Code Systems | License/Cost |
|:---|:---|:---|:---|
| **[[VSAC](https://vsac.nlm.nih.gov/)](https://vsac.nlm.nih.gov/)** (NLM) | US quality measures, eCQMs, HEDIS® | CMS/NCQA value sets, SNOMED CT, LOINC, ICD-10, RxNorm, CPT | Free (UMLS license required) |
| **[[Snowstorm](https://github.com/IHTSDO/snowstorm)](https://github.com/IHTSDO/snowstorm)** | SNOMED CT hosting with FHIR API | SNOMED CT + loadable FHIR resources (ICD, LOINC) | Open source |
| **[[HAPI FHIR JPA Server](https://hapifhir.io/)](https://hapifhir.io/)** | Custom terminology, flexible self-hosted | Any FHIR CodeSystem/ValueSet/ConceptMap | Open source |
| **[[Ontoserver](https://www.ontoserver.csiro.au/)](https://www.ontoserver.csiro.au/)** | Enterprise with syndication | SNOMED CT (multi-edition), LOINC, national extensions | Commercial |
| **[[LinuxForHealth FHIR Server](https://github.com/LinuxForHealth/FHIR)](https://github.com/LinuxForHealth/FHIR)** | IBM-backed open source option | Any FHIR-registered CodeSystem/ValueSet/ConceptMap | Open source |
| **[[Smile CDR](https://smilecdr.com/)](https://smilecdr.com/)** | Enterprise CDR with terminology | External vocabularies + remote delegation | Commercial |

**Most common for US quality measurement:** VSAC - requires free UMLS license

---

## Quick Start: Your First 7 Days

### Day 1-2: Get Access to Terminology
1. **Sign up for UMLS/VSAC** (required for US quality measures)
   - Register: https://uts.nlm.nih.gov/uts/signup-login
   - Generate API key: Profile → "My Profile" → Generate API Key
   - Test access: Try the VSAC browser at https://vsac.nlm.nih.gov/

2. **Test your first API call**
   ```bash
   # Get a value set definition (replace with your API key)
   curl -u apikey:YOUR_API_KEY \
     "https://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001"
   ```

### Day 3-4: Set Up Local Development
1. **Install a local terminology server** (choose one):
   - **HAPI FHIR JPA Server** (easiest): `docker pull hapiproject/hapi:latest`
   - **Snowstorm** (SNOMED-focused): `docker pull snomedinternational/snowstorm:latest`

2. **Load test terminology**
   - HAPI: Use `hapi-fhir-cli upload-terminology` command
   - Snowstorm: Load SNOMED RF2 files via API

3. **Configure your CQL engine** to point to your terminology server

### Day 5-7: Write and Test CQL
1. **Create your first CQL with terminology**
   ```cql
   library MyFirstMeasure version '1.0.0'
   
   using FHIR version '4.0.1'
   
   valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
   
   define "Has Diabetes Diagnosis":
     exists([Condition: "Diabetes"])
   ```

2. **Test with the [[CQL Testing Tool](https://www.antvaset.com/cql-testing-tool)](https://www.antvaset.com/cql-testing-tool)**
   - Paste your CQL
   - Connect to VSAC with your API key
   - Verify value set expansion works

3. **Common issues to check**:
   - Value set OID format correct? (should be like `2.16.840.1...`)
   - Terminology server accessible from your CQL engine?
   - API authentication working?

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
```bash
GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]
```

**Get expanded value set (all codes):**
```bash
GET https://cts.nlm.nih.gov/fhir/ValueSet/[VSAC_OID]/$expand
```

**Authentication:** Use your UMLS API key with Basic Auth

**Example with curl:**
```bash
curl -u apikey:YOUR_API_KEY \
  "https://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001/\$expand"
```

### 2. Declare Value Sets in CQL

```cql
valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
valueset "HbA1c Laboratory Test": '2.16.840.1.113883.3.464.1003.198.12.1013'
```

**With version (recommended for production):**
```cql
valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001' version '20230504'
```

### 3. Use Value Sets in CQL Logic

```cql
define "Has Diabetes":
  exists([Condition: "Diabetes"])

define "Recent HbA1c":
  [Observation: "HbA1c Laboratory Test"] O
    where O.issued during "Measurement Period"
```

### 4. Load Terminology into HAPI FHIR Server

**Using hapi-fhir-cli:**
```bash
# Download HAPI FHIR CLI
wget https://github.com/hapifhir/hapi-fhir/releases/latest/download/hapi-fhir-cli.jar

# Upload terminology (e.g., SNOMED CT)
java -jar hapi-fhir-cli.jar upload-terminology \
  -d r4 \
  -t http://localhost:8080/fhir \
  -u snomed
```

### 5. Configure CQL Engine for Terminology Service

**Example: Configure CQL execution engine**
```json
{
  "terminologyService": {
    "endpoint": "https://cts.nlm.nih.gov/fhir",
    "auth": {
      "type": "basic",
      "username": "apikey",
      "password": "YOUR_UMLS_API_KEY"
    }
  }
}
```

**For local development:**
```json
{
  "terminologyService": {
    "endpoint": "http://localhost:8080/fhir"
  }
}
```

### 6. Test Value Set Expansion

**Using FHIR REST directly:**
```bash
# Test if value set exists
curl "http://localhost:8080/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001"

# Expand to see all codes
curl "http://localhost:8080/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001/\$expand"
```

### 7. Remote Terminology Delegation (Smile CDR / HAPI)

**Configure remote terminology server:**
When you need to delegate terminology operations to an external server (e.g., VSAC) while maintaining local data:

```json
{
  "remoteTerminologyServers": [
    {
      "id": "vsac",
      "url": "https://cts.nlm.nih.gov/fhir",
      "auth": "basic",
      "username": "apikey",
      "password": "YOUR_API_KEY"
    }
  ]
}
```

---

## Testing Tools

**[[CQL Testing Tool](https://www.antvaset.com/cql-testing-tool)](https://www.antvaset.com/cql-testing-tool)** - Online tool that can expand value sets using VSAC while testing CQL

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
- **Supports:** SNOMED CT as primary; can load other code systems (ICD, LOINC) via FHIR or batch tooling
- **Docs:** 
  - [[FHIR API Usage Guide](https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md)](https://github.com/IHTSDO/snowstorm-x/blob/master/docs/using-the-fhir-api.md)
  - [[Snowstorm Tutorial](https://tutorial.termx.org/en/snowstorm)](https://tutorial.termx.org/en/snowstorm)
- **Quick Start:** `docker run -d -p 8080:8080 snomedinternational/snowstorm:latest`

**Snowstorm X** - FHIR-focused fork
- **Best for:** SNOMED IPS (International Patient Summary) terminology
- **Download:** https://github.com/IHTSDO/snowstorm-x
- **Docs:** [[SNOMED IPS Implementation Guide](https://docs.snomed.org/implementation-guides/snomed-ips-terminology-implementation-guide/3-using-a-terminology-server)](https://docs.snomed.org/implementation-guides/snomed-ips-terminology-implementation-guide/3-using-a-terminology-server)

**HAPI FHIR JPA Server** - Open source
- **Best for:** Loading custom terminology, flexible self-hosted solution
- **Download:** https://github.com/hapifhir/hapi-fhir-jpaserver-starter
- **Supports:** Any FHIR CodeSystem/ValueSet/ConceptMap you upload (commonly SNOMED CT, LOINC, ICD-10, RxNorm, UCUM)
- **Loading Terminology:** Use `hapi-fhir-cli upload-terminology` command for bulk loading
- **Docs:** [[Terminology Module Documentation](https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html)](https://hapifhir.io/hapi-fhir/docs/server_jpa/terminology.html)
- **Quick Start:** `docker run -p 8080:8080 hapiproject/hapi:latest`

### Enterprise Solutions

**Ontoserver** - CSIRO
- **Best for:** Enterprise terminology management with syndication and content ingestion
- **Info:** https://www.ontoserver.csiro.au/
- **Supports:** SNOMED CT (multiple editions), LOINC, national extensions (e.g., pCLOCD, CCDD), custom terminologies via syndication
- **Docs:** 
  - [[Docker Setup & API](https://www.ontoserver.csiro.au/docs/5/)](https://www.ontoserver.csiro.au/docs/5/)
  - [[Syndication & Content Ingestion](https://ontoserver-wp.csiro.au/technical-documentation/ontoserver-technical-documentation/syndication-and-content-ingestion/)](https://ontoserver-wp.csiro.au/technical-documentation/ontoserver-technical-documentation/syndication-and-content-ingestion/)
- **Note:** Commercial product with enterprise features

**Canada Health Infoway Terminology Server** (Ontoserver-based)
- **Best for:** Canadian implementations
- **Access:** https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/terminology-server
- **Supports:** SNOMED CT Canada, pCLOCD (LOINC Canada), CCDD and other Canadian terminology artifacts as FHIR CodeSystem/ValueSet/ConceptMap
- **Docs:** [[FHIR API Documentation](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)

**LinuxForHealth FHIR Server** (formerly IBM FHIR Server) - Open source
- **Best for:** IBM-backed open source option with strong terminology support
- **Download:** https://github.com/LinuxForHealth/FHIR
- **Supports:** Any terminologies represented as FHIR CodeSystem/ValueSet/ConceptMap registered in its FHIR registry
- **Deployment:** Available as WAR, ZIP, container, or Helm chart
- **Docs:** [[FHIR Terminology Guide](https://linuxforhealth.github.io/FHIR/guides/FHIRTerminologyGuide/)](https://linuxforhealth.github.io/FHIR/guides/FHIRTerminologyGuide/)
- **Note:** Includes standard clinical, lab, and medication code systems in examples

**Smile CDR** - Commercial with terminology module
- **Best for:** Enterprise CDR with integrated terminology capabilities
- **Info:** https://smilecdr.com
- **Supports:** External vocabularies (SNOMED CT, LOINC, etc.) loaded via `upload-terminology`; can delegate to remote terminology servers
- **Docs:** 
  - [[Terminology Features Overview](https://smilecdr.com/docs/terminology/introduction.html)](https://smilecdr.com/docs/terminology/introduction.html)
  - [[Loading Vocabularies](https://smilecdr.com/docs/smileutil/upload_terminology.html)](https://smilecdr.com/docs/smileutil/upload_terminology.html)
  - [[Remote Terminology Services](https://smilecdr.com/docs/validation_and_conformance/remote_terminology_services.html)](https://smilecdr.com/docs/validation_and_conformance/remote_terminology_services.html)
- **Note:** Commercial product; trial available from vendor

---

## Choosing a Terminology Server

### Decision Guide

**Working on US quality measures (eCQMs, HEDIS®)?**
→ **VSAC** is required. Get UMLS license immediately.

**Need to self-host for development/testing?**
→ Start with **HAPI FHIR JPA Server** (easiest) or **Snowstorm** (if SNOMED-focused)

**Building enterprise/production system?**
→ Consider **Ontoserver** or **Smile CDR** for commercial support

**Need Canadian terminologies?**
→ Use **Canada Health Infoway Terminology Server**

**Working with IBM ecosystem?**
→ Explore **LinuxForHealth FHIR Server**

### Key Considerations

1. **Code System Coverage**: Does it include the terminologies you need (SNOMED CT, LOINC, ICD-10, RxNorm)?
2. **Deployment Model**: Cloud-hosted vs self-hosted vs hybrid
3. **License Requirements**: UMLS license needed? Commercial licensing?
4. **Support & Maintenance**: Open source community vs vendor support
5. **Integration**: FHIR API compliance, remote delegation capability
6. **Scale**: Development/testing vs production load requirements

---

## Common Issues & Troubleshooting

### Value Set Expansion Fails
**Symptom:** CQL engine can't expand value sets
- ✅ Check terminology server is accessible from CQL engine
- ✅ Verify API authentication (UMLS API key for VSAC)
- ✅ Confirm value set OID format: `2.16.840.1.113883...`
- ✅ Check value set exists in terminology server

### Authentication Errors with VSAC
**Symptom:** 401 Unauthorized responses
- ✅ Regenerate API key in UMLS profile
- ✅ Use Basic Auth format: `apikey:YOUR_API_KEY`
- ✅ Verify UMLS license is active and approved

### Terminology Not Found
**Symptom:** CodeSystem or ValueSet returns 404
- ✅ HAPI/Snowstorm: Load terminology first using upload commands
- ✅ VSAC: Verify value set published and not retired
- ✅ Check correct terminology server endpoint in CQL engine config

### Performance Issues
**Symptom:** Slow value set expansion
- ✅ Enable caching in CQL engine configuration
- ✅ Pre-load/pre-expand commonly used value sets
- ✅ Consider local terminology server vs remote VSAC calls
- ✅ Use appropriate terminology server for scale (enterprise vs dev)

### Version Mismatches
**Symptom:** Different code counts than expected
- ✅ Verify value set version in CQL matches terminology server version
- ✅ VSAC: Check if using latest published version
- ✅ Consider version-specific value set references

---

## Where to Get Help

**Questions about terminology in CQL?**
- 💬 [[CQL Zulip Chat](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
- 📧 VSAC Support: https://www.nlm.nih.gov/vsac/support/index.html
- 📚 [[CQL Formatting & Usage Wiki](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)

---

## Related Pages

- [[Getting Started Guide](Getting-Started) - New to CQL
- [[Measure Developer Hub](Measure-Developer-Hub) - Authoring quality measures
- [[Engine Developer Hub]((Engine-Developer-Hub) - Implementing CQL engines

---

[[← Back to Home](Home)