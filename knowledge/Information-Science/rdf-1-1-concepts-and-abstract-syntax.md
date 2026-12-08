---
source_url: https://www.w3.org/TR/rdf11-concepts/
author: "Richard Cyganiak, David Wood, Markus Lanthaler (editors)"
date: 25-02-2014
source_version: W3C Recommendation, 25 February 2014
source_type: technical_standard
verified_against_source: true
verified_date: 2026-12-08
verification_scope: Reviewed the accessible original or redirected source; examples and interpretive cautions are supplementary. The date field preserves the existing repository date, not necessarily publication date.
difficulty: Intermediate
---

# RDF 1.1 Concepts and Abstract Syntax

## TL;DR

The RDF 1.1 specification defines the abstract graph and dataset model independently of concrete serialization formats.

## Core ideas

A graph is a set of triples. Subjects may be IRIs or blank nodes; predicates must be IRIs; objects may be IRIs, blank nodes or literals. Literals carry a lexical form and datatype, with a language tag for language-tagged strings. A dataset contains exactly one default graph and zero or more named graphs; a graph name may be an IRI or blank node. Blank-node labels are local identifiers, not globally meaningful names.

## Learning example and cautions

Example (supplementary): `ex:Sensor7 ex:reading "42"^^xsd:integer` is a valid triple with a typed literal object (assuming prefixes are defined). Reversing it would put a literal in the subject position, which is not valid RDF 1.1. Triple order and repeated identical triples do not change the graph. Use this versioned specification for precise definitions rather than treating it as a tutorial or claiming it is the latest version.

## Related note

[Related reading](what-is-rdf.md)

## Source

https://www.w3.org/TR/rdf11-concepts/
