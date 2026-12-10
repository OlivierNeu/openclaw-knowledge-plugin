---
title: Implementation reference
aliases:
  - openclaw-knowledge-plugin reference
tags:
  - reference
  - openclaw
  - knowledge
---

# Implementation reference

This document is the reference for what the plugin does. A change of behaviour
starts here, then reaches the code. The table under
[Reference implementation](#reference-implementation) is checked against the
code on every change.

## Role

The plugin gives an OpenClaw agent access to a document knowledge base. Before
the agent answers a person, the plugin looks for passages related to the
question and adds them to the message. The agent can also search the knowledge
base on demand during its work.

Two kinds of knowledge are searched: passages of documents that are close in
meaning to the question, and a graph of the people, things and relations the
documents mention.

An operator, or a client application such as Atrium, chooses which sources are
used for each agent, for each conversation, or for a single message.

## How it works

1. A message arrives. Messages that do not come from a person, such as
   scheduled or internal turns, are left untouched.
2. The plugin works out which sources apply to this turn. The setting for a
   single message comes first, then the conversation, then the agent, then the
   general configuration. An agent can only use the sources it is allowed to
   use.
3. A router decides whether a search can help. A greeting or a short
   acknowledgement triggers no search.
4. The selected sources are queried at the same time, within a fixed time
   budget. A source that is slow or fails does not block the others. When the
   budget is spent, the plugin continues with what has arrived.
5. Document passages can be re-ordered by relevance before they are used.
6. By default the passages are added to the current user message, not to the
   system instructions, so the stable part of the conversation stays identical
   from one turn to the next.
7. Results are remembered for the duration of a conversation, so a repeated
   question does not trigger the same search twice.
8. When reporting is enabled, the plugin reports for each turn which sources
   were used and which documents were retrieved. A client application can show
   this to the user. Reporting is off by default and its level of detail is
   configurable.

Rules that always apply:

- The plugin never prevents the agent from answering. Any failure results in a
  turn without added knowledge.
- A source that keeps failing is paused for a while, independently of the
  others.
- A test mode serves fixed answers without any knowledge base, for environments
  where none is available.

## Interfaces

The place of this repository among the other systems is described in the
internal architecture notes (private).

The plugin receives:

- from OpenClaw: each user message before the prompt is built, the identity of
  the agent and of the conversation, and its configuration;
- from a client such as Atrium, through the OpenClaw Gateway: the choice of
  sources for an agent, a conversation or a single message;
- from the PostgreSQL database with the pgvector extension: the stored document
  passages and their vectors;
- from the LightRAG service: answers drawn from the knowledge graph;
- from the Gemini embedding service: the vector of the question;
- from the Jina service, when enabled: the routing decision and the re-ordering
  of passages.

The plugin provides:

- to the agent: the knowledge added to the user message, and a search tool;
- to a client such as Atrium: the list of available sources, the policy in
  force, and the report of what was retrieved for each turn;
- to the operator: structured log events for each decision.

The plugin does not ingest documents. The knowledge base is filled by other
systems.

## Reference implementation

| Identifier | Element | Locations |
| --- | --- | --- |
| `openclaw-knowledge-plugin#hook.before-prompt-build` | Handler that adds knowledge to the user message before the prompt is built | `src/index.ts` |
| `openclaw-knowledge-plugin#retrieval.budget` | Parallel source queries under a time budget, with partial success | `src/retrieval.ts` |
| `openclaw-knowledge-plugin#source.pgvector` | Vector search on document passages, with the embedding of the question | `src/embeddings.ts`, `src/pgvector.ts` |
| `openclaw-knowledge-plugin#source.lightrag` | Knowledge graph query through LightRAG | `src/lightrag.ts` |
| `openclaw-knowledge-plugin#control-plane.policy` | Control plane and resolution of the policy in force for a turn | `src/control-plane.ts`, `src/policy.ts` |
| `openclaw-knowledge-plugin#provenance.events` | Report of the sources and documents used for a turn | `src/provenance.ts` |
| `openclaw-knowledge-plugin#router.jina` | Routing decision and re-ordering of passages | `src/jina/reranker.ts`, `src/router/index.ts` |
| `openclaw-knowledge-plugin#tool.knowledge-search` | On-demand search tool offered to the agent | `src/tool.ts` |

## Detailed documentation

| Element | Document |
| --- | --- |
| Handler, injection on the user message | [README, "Latency, caching and control plane"](../README.md#latency-caching-and-control-plane-v40) |
| Time budget and partial success | [README, "Time budgets and partial success"](../README.md#time-budgets-and-partial-success) |
| Vector search and embeddings | [README, "Data model"](../README.md#data-model) |
| Knowledge graph query | [README, "LightRAG query modes"](../README.md#lightrag-query-modes), [discovery mode specification](../doc/spec-v3.2.5-lightrag-discovery-mode.md) |
| Control plane and policies | [Atrium integration contract](atrium-integration.md), [README, "Named sources and policies"](../README.md#named-sources-and-policies) |
| Provenance report | [README, "Source attribution"](../README.md#source-attribution-provenance-v328) |
| Router and re-ordering | [README, "Jina integration"](../README.md#jina-integration-v320) |
| Search tool | [README, "`knowledge_search` tool"](../README.md#knowledge_search-tool) |
| Configuration | [README, "Configuration reference"](../README.md#configuration-reference) |
| History of changes | [CHANGELOG](../CHANGELOG.md) |

## Known gaps

Recorded on 2026-12-10. These documents are listed, not corrected, by the
change that introduced this reference.

- Two documentation folders coexist: `doc/` holds one specification, `docs/`
  holds the Atrium integration contract and this reference.
- `doc/spec-v3.2.5-lightrag-discovery-mode.md` is marked "Spec only" with an
  implementation deferred to June 2026. Nothing states whether it was
  implemented, replaced or abandoned.
- The README describes document ingestion with OCR by Mistral. Ingestion
  happens outside this repository and the statement was not verified.
- The README badge announces OpenClaw ≥ v2026.3.7, while `package.json`
  requires OpenClaw ≥ 2026.5.0.
- The README section "Release process" names the package
  `@olivierneu/openclaw-knowledge` and asks for an `NPM_TOKEN` secret, while the
  package is `@lacneu/openclaw-knowledge` and the release workflow publishes
  through npm Trusted Publishing without a token.
- `package-lock.json` is out of step with `package.json` for the `openclaw`
  development dependency: `npm ci` fails and the workflows fall back to
  `npm install`.
- The workflows reference actions by version tag, not by commit hash.
