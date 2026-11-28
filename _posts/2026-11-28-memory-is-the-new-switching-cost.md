---
layout: post
title: "Memory Is the New Switching Cost"
date: 2026-11-28
tags: [agents, AI, memory, portability]
---

Personal agents run 24/7, always on — but what does a long-running agent actually remember, and in what form, when the brain has short-term, long-term, and transient memory and agents have no agreed format at all? The model itself can't help: once deployed, its weights are frozen — it does not learn from use, and weights change only when the vendor retrains and redeploys — so everything personal has to live outside the weights, in the harness. And the harness is just data — markdown, text, a vector store — so memory is technically swappable, whether it lives in the cloud or on a small local device; the reason it doesn't move is that no vendor lets you move it, not that it can't be moved. The idea I keep coming back to is that memory is the bottleneck, because specialization is memory: the next step is vertical agents, and a legal agent without my legal history is just a generic model with a legal prompt. So the memory system is a systems problem — what stays in fast working memory, what gets compressed, what gets evicted, with provenance attached — the same problem as KV cache one level up; and the open question is who owns that layer, since the agent is not the model and not the prompt, it is the memory.
