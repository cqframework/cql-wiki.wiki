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
<h2>Where to Get Help</h2>
<p><strong>Questions about terminology in CQL?</strong></p>
<ul>
<li>💬 <a href="https://chat.fhir.org/#narrow/stream/179220-cql">CQL Zulip Chat</a></li>
<li>📧 <a href="https://www.nlm.nih.gov/vsac/support/index.html">VSAC Support</a></li>
<li>📚 <a href="https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki">CQL Formatting &amp; Usage Wiki</a></li>
</ul>
<hr>
<h2>Related Pages</h2>
<ul>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Getting-Started-with-Clinical-Quality-Language">Getting Started Guide</a> - New to CQL</li>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Measure-Developer-Hub">Measure Developer Hub</a> - Authoring quality measures</li>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Engine-Developer-Hub">Engine Developer Hub</a> - Implementing CQL engines</li>
<li><a href="https://github.com/cqframework/cql-wiki/wiki/Clinical-Data-Solution-Implementers"> - Clinical Data Solution Implementers Hub</li>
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

## Working with CQL and Terminology

### How CQL Uses Terminology Services

CQL doesn't store value sets - it references them by OID and relies on a terminology service to expand them at runtime. Your CQL engine needs to be configured to connect to a terminology service via FHIR API.

**Basic workflow:**
1. Declare value sets in CQL using their OID
2. CQL engine calls terminology service's `$expand` operation
3. Terminology service returns all codes in that value set
4. CQL engine uses those codes to filter data

### Declaring Value Sets in CQL

```cql
valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001'
valueset "HbA1c Laboratory Test": '2.16.840.1.113883.3.464.1003.198.12.1013'
```

**With version (recommended for production):**
```cql
valueset "Diabetes": '2.16.840.1.113883.3.464.1003.103.12.1001' version '20230504'
```

### Using Value Sets in CQL Logic

```cql
define "Has Diabetes":
  exists([Condition: "Diabetes"])

define "Recent HbA1c":
  [Observation: "HbA1c Laboratory Test"] O
    where O.issued during "Measurement Period"
```

---

## Configuring Your CQL Engine

Your CQL execution engine needs to know where to find terminology. Configuration varies by engine, but typically looks like:

**Connecting to VSAC:**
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

**Connecting to local server:**
```json
{
  "terminologyService": {
    "endpoint": "http://localhost:8080/fhir"
  }
}
```

---

## Getting Started by Use Case

### US Quality Measures (eCQMs, HEDIS®)

**You need: VSAC access**

1. **Get UMLS license** (free, required)
   - Register: https://uts.nlm.nih.gov/uts/signup-login
   - Generate API key: Profile → "My Profile" → Generate API Key

2. **Test VSAC access**
   ```bash
   curl -u apikey:YOUR_API_KEY \
     "https://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001"
   ```

3. **Configure your CQL engine** to point to `https://cts.nlm.nih.gov/fhir`

4. **Write CQL** using VSAC value set OIDs

**Key Resources:**
- [[VSAC FHIR API Documentation](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)
- [[CQL Terminology Documentation](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)

---

### Development/Testing Without Production Access

**You need: Local terminology server**

**Option 1: HAPI FHIR JPA Server (easiest)**
```bash
# Start server
docker run -p 8080:8080 hapiproject/hapi:latest

# Load terminology
wget https://github.com/hapifhir/hapi-fhir/releases/latest/download/hapi-fhir-cli.jar
java -jar hapi-fhir-cli.jar upload-terminology \
  -d r4 \
  -t http://localhost:8080/fhir \
  -u snomed
```

**Option 2: Snowstorm (SNOMED-focused)**
```bash
docker run -d -p 8080:8080 snomedinternational/snowstorm:latest
```

Configure your CQL engine to `http://localhost:8080/fhir` and test.

---

### Canadian Health Implementations

**You need: Canada Health Infoway Terminology Server**

- **Access:** https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/terminology-server
- **Includes:** SNOMED CT Canada, pCLOCD (LOINC Canada), CCDD
- **API Docs:** [[FHIR API Documentation](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)](https://infocentral.infoway-inforoute.ca/en/tools/standards-tools/4146-terminology-server-fhir-api)

---

### Enterprise Production Systems

**You need: Commercial or enterprise-grade server**

Consider **Ontoserver** or **Smile CDR** for:
- Commercial support
- SLA guarantees
- Advanced features (syndication, remote delegation)
- Enterprise scale

See [Terminology Server Options](#terminology-server-options) section below for details.

---

## Testing Your Setup

### Verify Terminology Server Access

```bash
# Test if server is accessible
curl "http://your-server/fhir/metadata"

# Test value set exists
curl "http://your-server/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001"

# Test value set expansion
curl "http://your-server/fhir/ValueSet/2.16.840.1.113883.3.464.1003.103.12.1001/\$expand"
```

### Test CQL with Terminology

1. Write simple CQL that uses a value set
2. Execute against test data
3. Verify value set expansion is working (check logs)
4. Confirm correct codes are being matched

**Testing tools:** TBD

---

## Common Issues & Solutions

### Value Set Expansion Fails
- ✅ Terminology server accessible from CQL engine?
- ✅ API authentication configured correctly?
- ✅ Value set OID format correct: `2.16.840.1.113883...`
- ✅ Value set exists in your terminology server?

### VSAC Authentication Errors (401)
- ✅ Regenerate API key in UMLS profile
- ✅ Use format: `apikey:YOUR_API_KEY` (not your username)
- ✅ UMLS license active and approved?

### Value Set Not Found (404)
- ✅ **VSAC:** Value set published and not retired?
- ✅ **Local server:** Did you load the terminology first?
- ✅ Check correct endpoint in CQL engine config

### Slow Performance
- ✅ Enable caching in CQL engine
- ✅ Pre-expand commonly used value sets
- ✅ Use local server for development vs. remote VSAC

### Different Code Counts Than Expected
- ✅ Check value set version in CQL vs. server
- ✅ VSAC: Using latest published version?
- ✅ Use version-specific references in production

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

## Additional Resources

### Official Documentation

| Resource | What It Covers |
|:---|:---|
| **[[CQL Spec: Author's Guide](https://cql.hl7.org/02-authorsguide.html#terminology)](https://cql.hl7.org/02-authorsguide.html#terminology)** | Official CQL terminology syntax |
| **[[CQL Terminology in CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Terminology-in-CQL)** | How to declare and use terminology in CQL |
| **[[FHIR Terminology Service for VSAC](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)** | REST API documentation for accessing VSAC |

### Tutorials & Examples

| Resource | Format | Description |
|:---|:---:|:---|
| **[[Cooking with CQL - Terminology Session](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)** | Written | Community examples and Q&A |
| **[[FHIR 101: CQL and FHIR for eCQMs](https://ecqi.healthit.gov/sites/default/files/FHIR-101-Cooking-with-CQL-508.pdf)](https://ecqi.healthit.gov/sites/default/files/FHIR-101-Cooking-with-CQL-508.pdf)** | PDF/Slides | CMS tutorial on terminology with CQL |
| **[[US Core Terminology Guide](https://www.hl7.org/fhir/us/core/terminology.html)](https://www.hl7.org/fhir/us/core/terminology.html)** | Web | How to access VSAC value sets via FHIR |

---

## Where to Get Help

**Questions about terminology in CQL?**
- 💬 [[CQL Zulip Chat](https://chat.fhir.org/#narrow/stream/179220-cql)](https://chat.fhir.org/#narrow/stream/179220-cql)
- 📧 VSAC Support: https://www.nlm.nih.gov/vsac/support/index.html
- 📚 [[CQL Formatting & Usage Wiki](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)

---

## Related Pages

- [Getting Started Guide](Getting-Started-with-Clinical-Quality-Language) - New to CQL
- [Measure Developer Hub](Measure-Developer-Hub) - Authoring quality measures
- [Engine Developer Hub](Engine-Developer-Hub) - Implementing CQL engines
- [Clinical Data Solution Implementer](Clinical-Data-Solution-Implementers) - Users that want to implement CQL in their solutions

---

[← Back to Home](Home)