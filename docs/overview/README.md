# Agronomy Ontology (AgrO) at a glance

![Agronomy Ontology (AgrO) overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from AgrO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (25), Occurrents (9) |
| Reused ontologies | Environment Ontology (644), ChEBI chemicals (581), Units (UO) (527), NCBI Taxonomy (400), Plant Trait Ontology (300), Information artifacts (IAO) (185), PATO qualities (159), OBI investigations (131) |
| Domain | Agricultural process (175), Agricultural implement (99), Pest control date (49), Agronomic fertilizer (38), Application method (26), Nitrogen area density (24), Irrigation date (19), Mulch (14) |

## Relationships on the map

- Agricultural implement → `participates in` → Agricultural process
- Environment Ontology → `characteristic of` → ChEBI chemicals
- Environment Ontology → `has quality` → PATO qualities
- Pest control date → `characteristic of` → Agricultural process
- Agricultural process → `occurs in` → Environment Ontology
- Nitrogen area density → `characteristic of` → ChEBI chemicals
- Irrigation date → `characteristic of` → Agricultural process
- Plant Trait Ontology → `characteristic of` → ChEBI chemicals

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
