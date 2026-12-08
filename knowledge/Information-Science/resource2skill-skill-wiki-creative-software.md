---
source_url: https://arxiv.org/html/2606.29538v4
author: "Yijia Fan, Zonglin Di, Zimo Wen, Yifan Yang, Mingxi Cheng, Qi Dai, Bei Liu, Kai Qiu, Yue Dong, Ji Li, Chong Luo"
date: 21-07-2026
source_version: arXiv v4
source_version_date: 2026-07-17
source_type: research_paper
verified_against_source: true
verified_date: 2026-12-08
verification_scope: Reviewed the accessible original or redirected source; examples and interpretive cautions are supplementary. The date field preserves the existing repository date, not necessarily publication date.
difficulty: Advanced
---

# Resource2Skill: Distilling Executable Skills from Human-Created Resources for Software Agents

## TL;DR

Resource2Skill converts human-created multimodal resources into reusable procedural knowledge for software agents.

## Core ideas

The system constructs a hierarchical Skill Wiki containing instructions, code, visual references and provenance. Agents retrieve and combine skills, with optional online acquisition when library coverage is insufficient. Evaluation spans presentations, spreadsheets, web development, Blender, Reaper, CAD and Unreal Engine 5. The authors report an average improvement of 11.9 percentage points over no-skill agents and better scores than the stronger harness baseline in 26 of 28 model-domain comparisons.

## Learning example and cautions

Interpretation: procedural knowledge organization can improve agent execution, not just retrieval of facts. Limitations include reliance on available tool interfaces and procedural resources, mostly model-based artifact judging, added latency for online acquisition, and no matched-budget comparison against raw-resource retrieval. The Skill Wiki is not claimed to be an RDF/OWL ontology. Keep this interdisciplinary paper here as an applied knowledge-organization example.

## Related note

[Related reading](../Software-Engineering/harness-handbook-evolving-agent-harnesses.md)

## Source

https://arxiv.org/html/2606.29538v4
