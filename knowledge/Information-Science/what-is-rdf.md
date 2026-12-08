---
source_url: https://www.ontotext.com/knowledgehub/fundamentals/what-is-rdf/
author: "Graphwise (current page; previous attribution Vladimir Alexiev)"
date: 24-05-2024
source_resolved_url: https://graphwise.ai/fundamentals/what-is-rdf//
source_type: learning_article
verified_against_source: true
verified_date: 2026-12-08
verification_scope: Reviewed the accessible original or redirected source; examples and interpretive cautions are supplementary. The date field preserves the existing repository date, not necessarily publication date.
difficulty: Beginner
---

# What Is RDF? Knowledge Graph Foundations

## TL;DR

RDF represents data as statements linking resources and values, allowing independently maintained datasets to be combined.

## Core ideas

A triple consists of a subject, predicate and object. Identifiers help link resources across datasets; named graphs can organize statements by context. RDF works alongside RDFS and OWL for vocabulary and ontology modeling, and SPARQL for querying. The article also discusses statement metadata through RDF-star; that extension is not part of the original RDF 1.1 abstract syntax.

## Learning example and cautions

Example (supplementary, Turtle):

```turtle
@prefix ex: <https://example.org/> .
ex:Motor42 ex:hasSensor ex:Sensor7 .
ex:Sensor7 ex:measures "temperature" .
```

RDF is a data model, not a database product or a single file format. Flexible schemas do not eliminate the need for agreed vocabulary.

## Related note

[Related reading](rdf-1-1-concepts-and-abstract-syntax.md)

## Source

https://www.ontotext.com/knowledgehub/fundamentals/what-is-rdf/
