# Getting Started with CQL

Whether you're developing measures, building engines, or using CQL in implementation guides, this guide will help you get up and running.

Choose your path below to get started.



## 🎯 Choose Your Path

| 📊 **Measure Developer** | ⚙️ **Engine Developer** | 👤 **Clinical Data Solution Implementer** |
|:---|:---|:---|
| Authoring quality measures and clinical decision support | Building CQL execution engines and infrastructure | Using CQL in implementation guides |
| **[Start Here →](#-measure-developer-path)** | **[Start Here →](#%EF%B8%8F-engine-developer-path)** | **[Start Here →](#clinical-data-solution-implementer)** |

---

## 📊 Measure Developer Path

> **Goal:** Write CQL to define quality measure logic and clinical decision support rules

### Your 6-Step Roadmap

| Step | Action | Resources |
|:---:|:---|:---|
| **1** | **Set up tools** | [VS Code](https://code.visualstudio.com/) • [CQL Plugin](https://github.com/cqframework/vscode-cql/wiki/User-Guide) • [MADiE](https://madie.cms.gov/) |
| **2** | **Learn basics** | [Session 63: Beginning CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples) • [CQL Spec Ch. 2](https://cql.hl7.org/) • [Cheat Sheet](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf) |
| **3** | **Study examples** | [Example Measures](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Example-Measures) • [Current eCQMs](https://ecqi.healthit.gov/ecqms) |
| **4** | **Follow conventions** | [Formatting Guide](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Formatting-Conventions) • [Authoring Patterns](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Authoring-Patterns) |
| **5** | **Get help** | [chat.fhir.org #cql](https://chat.fhir.org/#narrow/stream/179220-cql) • [Q&A Index](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Q&A-Index---All-Categories) |
| **6** | **Using CQL with Terminology Services** |[Using CQL With Terminology Services](Using-CQL-With-Terminology-Servers)|

**Ready to dive deeper?** [→ Go to Measure Developer Hub](Measure-Developer-Hub)

---

## ⚙️ Engine Developer Path

> **Goal:** Implement CQL parsers, evaluators, and execution infrastructure

### Your 6-Step Roadmap

| Step | Action | Resources |
|:---:|:---|:---|
| **1** | **Understand architecture** | [CQL Specification](https://cql.hl7.org/) • [ELM Model](https://cql.hl7.org/elm.html) • [Reference Implementations](#reference-implementations) |
| **2** | **Set up environment** | Clone reference implementation • [CQL Translator](https://github.com/cqframework/clinical_quality_language) |
| **3** | **Build core features** | Start with data types → operators → retrieves → queries |
| **4** | **Test conformance** | [CQL Test Suite](https://github.com/cqframework/cql-tests) • Run tests regularly |
| **5** | **Join community** | [CQL Developers Stream](https://chat.fhir.org/#narrow/stream/179220-cql) • [HL7 Connectathons]
| **6** | **Using CQL with Terminology Services** |[Using CQL With Terminology Services](Using-CQL-With-Terminology-Servers)|(https://www.hl7.org/events/fhir-connectathon/) • [GitHub Issues](https://github.com/cqframework/clinical_quality_language/issues) |

**Ready to dive deeper?** [→ Go to Engine Developer Hub](Engine-Developer-Hub)

---

## 👤Clinical Data Solution Implementer

> **Goal:** Understand and implement CQL logic from implementation guides like Da Vinci and HEDIS

### Your 6-Step Roadmap

| Step | Action | Resources |
|:---:|:---|:---|
| **1** | **Learn to read CQL** | [Understanding Basics](#understanding-cql-basics) • [Session 63: Beginning CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples) • [Cheat Sheet](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf) |
| **2** | **Understand your IG** | Review clinical logic • Identify data elements • Understand populations |
| **3** | **Choose tools** | Select [CQL Engine](#reference-implementations) • Set up data mapping • Test with samples |
| **4** | **Validate and test** | Use IG test cases • Verify data requirements • Check expected outcomes |
| **5** | **Get support** | [Da Vinci Project](http://hl7.org/fhir/us/davinci/) • [chat.fhir.org #cql]
| **6** | **Using CQL with Terminology Services** |[Using CQL With Terminology Services](Using-CQL-With-Terminology-Servers)|(https://chat.fhir.org/#narrow/stream/179220-cql) • [eCQI Resource Center](https://ecqi.healthit.gov/) |

**Ready to dive deeper?** [→ Go to Clinical Data Solution Implementers](Clinical-Data-Solution-Implementers)

---

## Understanding CQL Basics

### Your First CQL Library

Here's a simple CQL library structure:

```cql
library MyFirstMeasure version '1.0.0'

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
```

**Key Components:**
1. **Library declaration** - Names and versions your library
2. **Using declaration** - Specifies your data model (FHIR or QDM)
3. **Include statements** - Imports shared libraries
4. **Value set declarations** - References to standard terminologies
5. **Define statements** - Your clinical logic expressions

### Reading CQL Expressions

**Retrieving Data:**
```cql
// Get all conditions with a specific code
[Condition: "Diabetes"]

// Filter the results
[Condition: "Diabetes"] C
  where C.clinicalStatus ~ "active"
```

**Queries with Timing:**
```cql
// Find encounters in a specific period
[Encounter: "Inpatient"] E
  where E.period during "Measurement Period"
```

**Calculations:**
```cql
// Calculate age at a specific date
AgeInYearsAt(start of "Measurement Period")

// Calculate duration
duration in days of EncounterPeriod
```

---

## Essential Resources

### Core Documentation
- **[CQL Specification](https://cql.hl7.org/)** - Official language specification
- **[CQL Formatting & Usage Wiki](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki)** - Community best practices
- **[eCQI Resource Center](https://ecqi.healthit.gov/cql)** - CMS resources and FAQs

### Tools
- **[VS Code CQL Plugin](https://github.com/cqframework/vscode-cql/wiki/User-Guide)** - Authoring environment
- **[CQL Translator](https://github.com/cqframework/clinical_quality_language)** - Validation and translation
- **[CQL Evaluation Service](https://cql.dataphoria.org/)** - Test CQL in your browser

### Learning Resources
- **[Cooking with CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples)** - 90+ tutorial sessions
- **[Example Measures](https://ecqi.healthit.gov/ecqms)** - Published measures with CQL
- **[CQL Cheat Sheet](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/blob/master/Source/CheatSheet/CQL%20Cheat%20Sheet.pdf)** - Quick reference

---

## Reference Implementations

If you're building or evaluating CQL engines:

- **[Java CQL Engine](https://github.com/cqframework/cql-engine)** - Reference implementation in Java
- **[.NET CQL Engine](https://github.com/FirelyTeam/cql-sdk-dotnet)** - Implementation for .NET
- **[CQL Evaluator](https://github.com/DBCG/cql-evaluator)** - FHIR-focused evaluation service

---

## Data Models

CQL works with different healthcare data models:

### FHIR (Recommended for new projects)
- Modern, API-first standard
- Used with QI-Core profiles
- Growing adoption across the industry
- **[FHIR Specification](https://www.hl7.org/fhir/)**
- **[QI-Core Profiles](http://hl7.org/fhir/us/qicore/)**

### QDM (Existing measures)
- Established for quality measures
- Used in many current CMS eCQMs
- Gradually transitioning to FHIR
- **[QDM Specification](https://ecqi.healthit.gov/qdm)**

---

## Community & Support

### Get Help
- **Real-time chat:** [chat.fhir.org #cql](https://chat.fhir.org/#narrow/stream/179220-cql)
- **Email support:** [ecqi@lantanagroup.com](mailto:ecqi@lantanagroup.com)
- **GitHub issues:** [CQL Specification Issues](https://github.com/cqframework/clinical_quality_language/issues)

### Stay Connected
- **Monthly webinars:** [Cooking with CQL](https://github.com/cqframework/CQL-Formatting-and-Usage-Wiki/wiki/Cooking-with-CQL-Examples) (2nd Thursday)
- **Connectathons:** [HL7 FHIR Connectathon](https://www.hl7.org/events/fhir-connectathon/)
- **Mailing lists:** [CQL Discussion List](https://chat.fhir.org/#narrow/stream/179220-cql)

---

## Next Steps

Choose your path above to access role-specific resources and guidance:
- **[Measure Developer Hub](Measure-Developer-Hub)** - Authoring measures and CDS
- **[Engine Developer Hub](Engine-Developer-Hub)** - Building CQL engines
- **[Clinical Data Solution Implementers](Clinical-Data-Solution-Implementers)** - Using CQL for measuring clinical outcomes

---

[← Back to Home](Home)
