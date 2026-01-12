<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Engine Developer Hub</h1>
<p>Welcome to the Engine Developer community! This section is for those implementing CQL execution engines, building parsers, and developing supporting infrastructure.</p>
<hr>
<h2>New to CQL Engine Development?</h2>
<p><strong>→ Start with <a href="https://github.com/cqframework/cql-wiki/wiki/Getting-Started-with-Clinical-Quality-Language/">Getting Started with Clinical Quality Language</a></strong> - Understand CQL architecture and set up your environment</p>
<p>Already building? Use the documentation matrix below to find what you need.</p>
<hr>
<h2>Documentation Matrix</h2>

| **Type** | **Specification** | **Implementation Guidance** | **Model** | **Content** |
|:---|:---|:---|:---|:---|
| **HL7 Published** | • [FHIR CR](http://hl7.org/fhir/)<br>• [CQL](https://cql.hl7.org/)<br>• [Using CQL](http://hl7.org/fhir/uv/cql/)<br>• [QM IG](http://hl7.org/fhir/us/cqfmeasures/)<br>• [DEQM IG](http://hl7.org/fhir/us/davinci-deqm/) | • [FHIRHelpers](https://www.fhir.org/guides/cqf/common/Library-FHIRHelpers.html)<br>• [FHIRCommon](http://fhir.org/guides/cqf/common/)<br>• [CQL US](http://hl7.org/fhir/us/cql/) | • [US Core](http://hl7.org/fhir/us/core/)<br>• [QI-Core](http://hl7.org/fhir/us/qicore/)<br>• [CARIN BB](http://hl7.org/fhir/us/carin-bb/) | |
| **Community** | • [Conventions](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions)<br>• [Well-known Tags](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)<br>• [Message Codes](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/CQL-Error-Messages) | • [Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns)<br>• [Cooking with CQL Examples](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples) | | • [CQFramework Content IGs](https://github.com/cqframework)<br>• [Opioid MME](https://github.com/cqframework/opioid-mme-r4)<br>• [Community Projects](https://github.com/cqframework) |
| **Vendor/Program-specific** | • Vendor Reporting IGs<br>• NCQA HEDIS IG | | | • [CMS Program Measures](https://ecqi.healthit.gov/ecqms)<br>• [HEDIS Measures](https://www.ncqa.org/hedis/)<br>• [WHO SMART Guidelines](https://www.who.int/teams/digital-health-and-innovation/smart-guidelines) |

---

## Core Implementation Resources

### Reference Implementations

Study and contribute to existing CQL engines:

- **[Java CQL Engine](https://github.com/cqframework/clinical-reasoning)** - Reference implementation in Java
- **[.NET CQL SDK](https://github.com/FirelyTeam/firely-cql-sdk)** - Implementation for .NET
- **[JavaScript CQL Execution Framework](https://github.com/cqframework/clinical_quality_language/wiki/Community-Projects#javascript-execution-engine)** - Reference implementation in JavaScript

### Essential Specifications

- **[CQL Specification](https://cql.hl7.org/)** - Language syntax and semantics
- **[Expression Logical Model (ELM)](https://cql.hl7.org/elm.html)** - Abstract syntax tree representation
- **[Using CQL with FHIR IG](http://hl7.org/fhir/uv/cql/)** - Integration patterns

### Testing & Conformance

- **[CQL Test Suite](https://github.com/cqframework/cql-tests)** - Conformance test cases
- **[CQL Test Runner](https://github.com/cqframework/cql-tests-runner/tree/main)** - Node.js app to run unit tests against any public-facing CQL Engine endpoint
- **[CQL Test Results](https://github.com/cqframework/cql-tests-results)** - Repository of test results against known engines

- **[CQL Translator](https://github.com/cqframework/clinical_quality_language)** - Reference translator/validator
- **[HL7 Connectathons](https://www.hl7.org/events/fhir-connectathon/)** - Testing events

---

## Implementation Topics

### Architecture Patterns
- Parser design and implementation
- ELM evaluation strategies
- Data provider interfaces
- Terminology service integration
- Optimization approaches

### Data Integration
- **[FHIR Integration](http://hl7.org/fhir/uv/cql/using-cql.html#data-model)** - Working with FHIR resources
- **[QDM Integration](https://ecqi.healthit.gov/qdm)** - Quality Data Model support
- Custom data model adapters

### Advanced Topics
- Query optimization
- Parallel execution
- Incremental evaluation
- Caching strategies
- Error handling and debugging

---

## Community & Support

- **Real-time chat:** [CQL Stream on chat.fhir.org](https://chat.fhir.org/#narrow/stream/179220-cql)
- **GitHub issues:** [CQL Specification Issues](https://github.com/cqframework/clinical_quality_language/issues)
- **Connectathons:** [HL7 FHIR Connectathon](https://www.hl7.org/events/fhir-connectathon/)
