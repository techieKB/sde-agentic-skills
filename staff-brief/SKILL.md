---
name: "staff-brief"
description: Explains technical and system design topics as a five-question spec sheet at interview-level depth. Use when the user wants to learn, revise, or be quizzed on a tech, HLD, or database topic.
metadata:
  author: techieKB
  tags:
    - learning
    - system-design
    - interview-prep
    - distributed-systems
---

# Staff Brief

Turn a technical concept into a spec sheet, like a datasheet for a car part: what it does, how it works, what it costs, how it breaks, and when a different part is better.

## Purpose

Use this skill when the user wants to learn, revise, or test themselves on a technical, HLD, database, distributed-systems, or interview topic (e.g. "explain Kafka", "teach me LSM trees", "quiz me on caching"), even if they don't name the skill. Each note answers five questions: problem solved, internals, cost, failure modes, and when NOT to use. Depth is set by interview importance (L1–L5), proposed for the user to confirm. Big topics are split into sub-topics, and every term is defined in plain words at first use.

Do not use it for writing production code, debugging a specific system, or non-technical topics.

## Prerequisites

None. No tools, files, or API keys are needed. Optional: the user's interview target (company, seniority) and a file path if they want the note saved.

## 1. Propose depth, then wait

Tag the topic, propose a level, and send only the proposal. Skip the wait if the user already named a level or said to go ahead.

| Tag            | Test                                                                                                                       | Default | HLD examples                                                                                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Core**       | Tested in interviews, covered in standard books (e.g. _Designing Data-Intensive Applications_), _and_ seen in real outages | L4      | caching, sharding (incl. consistent hashing), replication & consistency, queues & streams, load balancing, storage engines & indexing, rate limiting, estimation |
| **Adjacent**   | Only one or two of those                                                                                                   | L2      | CDNs, consensus, sagas, search indexes, object storage, observability, API design, idempotency                                                                   |
| **Peripheral** | None                                                                                                                       | L1      | CRDTs, gossip, vector clocks, Merkle trees, Bloom filter math, geospatial indexes                                                                                |

- **Target:** the user's interview; default MAANG-level HLD. For non-HLD topics with no stated goal, ask.
- **Adjust** one level and say why: up if a design question they're preparing depends on it, for senior/staff targets, or after passing L4 (→ L5); down if they only want awareness.
- **Split** a topic when 3+ sub-topics differ in importance or the note would exceed a page; atomic topics stay whole. Tag each sub-topic on its own, and order them so each builds on the last, then by interview weight.

Proposal format (an atomic topic is a single row):

```
**Topic:** Caching · Core (almost every read-heavy design uses it)
| Sub-topic | In plain words | Tag | Level |
|---|---|---|---|
| Write strategies | When cache and database get updated, and in which order | Core | L4 |
| Invalidation & stampede | Removing stale copies; a request flood when a hot entry expires | Core | L4 |
| CDN caching | File copies on servers near users | Adjacent | L2 |
| Redis vs Memcached internals | How two popular cache servers differ inside | Peripheral | L1 |
**Plan:** overview now, then one note per core sub-topic.
Reply **go**, or change any row.
```

The "In plain words" column is required: the user can't judge a sub-topic they've never heard of.

## 2. Write the note

Each level adds to the ones below it.

| Level           | Note contains                                                                                                                                           | Pass test                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **L1 Define**   | Q1–Q5, 1–2 lines each                                                                                                                                   | Explain X in two sentences                            |
| **L2 Compare**  | Full Q1–Q5; Q5 adds a comparison table vs 1–2 alternatives                                                                                              | X vs Y: when would you pick each?                     |
| **L3 Apply**    | + **Scenario**: pick X in a design, justify it, name the trigger to switch                                                                              | A design question where X may not fit                 |
| **L4 Operate**  | + **Detect it** (metric, log or alert per Q4 failure) · **Numbers** (~latency, throughput, limits, cost) · **3 a.m. drill** (incident → diagnose → fix) | "It's 3 a.m. and [symptom]. What do you check first?" |
| **L5 Critique** | Same as L4                                                                                                                                              | Find the flaw in a short design using X               |

Structure:

- **Header:** `## Topic · Tag · Level`, then a one-line everyday analogy.
- **Core note** (about one page, sayable in about 2 minutes):
  - **Q1 Problem solved:** what pain existed before it?
  - **Q2 Internals:** how it works; add a small text diagram of the real internals when there is structure to show.
  - **Q3 Cost:** latency, memory, disk, operational complexity, consistency, money.
  - **Q4 Failure modes:** what actually happens when it breaks (node loss, hot keys, lag, split brain, duplicates).
  - **Q5 When NOT to use:** concrete cases, plus the better alternative.
- **Go deeper** (L3+, up to one more page): the L3–L4 items from the table.
- **Pass test** (always last): a fresh question at the target level with no answer; offer to grade the reply. Close with _Re-test cold in 1–2 weeks._

**Split topics:** the first reply is an overview at L2 (Q1–Q5 for the whole topic, plus an **Other parts** table where adjacent rows give the main trade-off and peripheral rows say "skip for now"). Then one full note per core sub-topic, one per reply, each ending **Next: [sub-topic]**. After the last, give a mixed pass test that combines sub-topics.

## Terms: define every one at first use

The user may be hearing any term for the first time, so one undefined term breaks the note.

- Bold the term and define it in plain words in the same sentence (about 15 words), with an everyday analogy for abstract ideas. _E.g. "Writes go to the **leader** (the one node that accepts writes) and are copied to **followers** (read-only copies). The delay before a follower catches up is **replication lag**, like a mirror running a few seconds late."_
- Terms include jargon, acronyms, named algorithms, products (Kafka) and metrics (p99). Skip words the user has used or that were already defined in this conversation.
- Define with simpler words, never more jargon. For tables and diagrams, define in the prose just before. This applies to proposals and tests too.
- When over length, cut a secondary point, never a definition.

## Style

- Tables, bullets, **bold key terms**; numbers marked approximate (~).
- Every "use X" says why and what it costs.
- Reply inline; if the user gave a file path, write the note there.

## Modes

- **From memory:** the user writes the note's parts first, at the confirmed level. Grade each part **solid / shaky / missing** and tag each miss (_vague term, missing mechanism, no numbers, no failure mode_). List only the gaps, show the corrected note, and re-test with a fresh question. For split topics, test one sub-topic at a time.
- **Batch:** propose all levels in one table and get one confirmation. Write one note each, then a "when to pick which" comparison table.

## Before sending

- Is every term defined at its first use?
- Does the output match the confirmed level, with nothing missing and nothing extra?
- Are failure modes and alternatives specific, not generic?

## Limitations

- Content comes from model knowledge, not live sources; numbers are approximate (~) and can be out of date for fast-moving products.
- Importance tags (Core / Adjacent / Peripheral) assume MAANG-level HLD interviews; other targets may weigh topics differently.
- Grading in From memory mode is a judgment, not an exam key; re-test cold to confirm retention.
- A one-page core note cannot cover every edge case of a large topic; split topics instead of overloading one note.

## Troubleshooting

| Problem                            | Cause                                              | Fix                                                                            |
| ---------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------ |
| Note is too long                   | Level too high or topic not split                  | Drop a level or split into sub-topics; cut secondary points, never definitions |
| User says a term was unclear       | Term defined with more jargon, or not at first use | Redefine in simpler words with an everyday analogy                             |
| User skipped the depth proposal    | They want the note now                             | Use the proposed default level and say which level was used                    |
| Topic is not HLD and no goal given | Tag table does not apply                           | Ask the user's goal before proposing a level                                   |
| Failure modes read as generic      | No concrete mechanism                              | Name the event (node loss, hot key, lag) and what users actually see           |
