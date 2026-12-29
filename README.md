## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Agronomy Ontology · Independent study guide

[Explore Agronomy Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#agro-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/agro/) · [Publisher resource](https://obofoundry.org/ontology/agro.html)

2022-11-02 · CGIAR. Release OWL, including its merged imports. [Publisher download](https://raw.githubusercontent.com/AgriculturalSemantics/agro/fee03c846051cb96bb559086fcb169db34bb3959/agro.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Agronomy Ontology (AgrO) architecture: top level, reused ontologies, domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/agro/"><img src="https://raw.githubusercontent.com/thompson-axiomata/agro/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Agronomy Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/agro/) · 864 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/agro.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/agro> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/agro/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/agro.html) |

Describe field trials with shared terms for practices, techniques and variables such as tillage and irrigation.

```mermaid
flowchart LR
    A["Plot"] -->|"receives"| B["Drip irrigation"]
    B -->|"affects"| C["Grain yield"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [AgriculturalSemantics/agro](https://github.com/AgriculturalSemantics/agro) at [`fee03c8460`](https://github.com/AgriculturalSemantics/agro/commit/fee03c846051cb96bb559086fcb169db34bb3959). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/agro/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=agro">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=agro">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=agro">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=agro">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=agro">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=agro">Book a call</a></p>

---

[![Build Status](https://travis-ci.org/AgriculturalSemantics/agro.svg?branch=master)](https://travis-ci.org/AgriculturalSemantics/agro) [![DOI](https://zenodo.org/badge/60259622.svg)](https://zenodo.org/badge/latestdoi/60259622)

# AgrO
AgrO, the Agronomy Ontology, describes agronomic practices, techniques, and variables used in agronomic experiments. AgrO is being built using traits identified by agronomists, the ICASA variables, and other existing ontologies such as ENVO, UO, PATO, IAO, and CHEBI. Further, AgrO powers AgroFIMS, the Agronomy Fieldbook and Information Management System modeled on a CGIAR Breeding Management System to capture agronomic data.


# Requesting a new term or suggesting an edit of existing terms

We welcome your contribution to the ontology. If you notice a term is missing or would like to suggest any update (definition, name, synonym, position) of an existing term, please open a new issue following the steps below to submit your request.

1. Go to the **Issues** tab
2. Open a **New issue**
3. Fill the issue with the following information:

|               | Mandatory information | Optional information |
| ------------- | ------------- | ------------- |
| Requesting a new term | <ul><li>Title: Start by **NTR** followed by your term (i.e. NTR:Tillage)</li><li>Definition of the new term</li><li>Link to the definition source</li></ul> |<ul><li>Position of the term in the ontology</li><li>Link to other terms</li><li>Possible synonyms for the new term</li><li>Your ORCID, so we can cite you as the creator of the term</li>|
|Updating the definition of an existing term | <ul><li>Title: Start by **Edit def** followed by the term to edit (i.e. Edit def:Irrigation)</li><li>URI of the existing term</li><li> New definition</li><li>Link to the new definition source</li></ul> |<ul><li>Your ORCID, so we can cite you as contributor to the term</li>|
|Adding a synonym | <ul><li>Title: Start by **Synonym** followed by the existing term to add the synonym to (i.e. Synonym:Baler)</li><li>URI of the existing term</li><li> Synonym to add</li></ul> |<ul><li>Link to sources supporting your edit</li><li>Your ORCID, so we can cite you as contributor to the term</li>|
|Other edits of an existing term | <ul><li>Title: Start by **Edit** followed by the term to edit (i.e. Edit:Irrigation)</li><li>URI of the existing term</li><li>Precise the edit you would like to make</li></ul> |<ul><li>Link to sources supporting your edit</li><li>Your ORCID, so we can cite you as the creator of the term</li>|

5. Click on **Submit new issue** to validate your entry. We will get back to you soon!

# Contact

In general, posts to our GitHub issue tracker are recommended, however, if needed, you can contact the ontology curator by sending an e-mail [here](mailto:c.aubert@cgiar.org).

# License
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Agronomy Ontology</span> by <span xmlns:cc="http://creativecommons.org/ns#" property="cc:attributionName">https://github.com/AgriculturalSemantics/agro</span> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.

# Cite as
Aubert C., Buttigieg P.L., Laporte M.A., Devare M., Arnaud E., (2017) CGIAR Agronomy Ontology, http://purl.obolibrary.org/obo/agro.owl, licensed under CC BY 4.0
