---
type: concept
aliases: ["Supervised ML"]
---

# Supervised Learning

A machine-learning approach in which a model learns a mapping from inputs to outputs
using a dataset of **labeled examples** — each training instance pairs an input with
the correct answer. The model adjusts its parameters to reduce the gap between its
predictions and those labels, so it can generalize to inputs it has not seen.

Two canonical task types:

- **Classification** — predict a discrete label (e.g. spam vs. not spam).
- **Regression** — predict a continuous value (e.g. the price of a house).

It contrasts with unsupervised learning, which finds structure in unlabeled data,
and with [[concepts/reinforcement-learning]], which learns from reward signals
rather than fixed labels.

## Mentions in Sources
- [[sources/karpathy-llm-wiki-gist_a1b2c3]]: labeled data is the substrate the wiki's pages are distilled from.

## Related Pages
- [[concepts/neural-networks]]
- [[entities/large-language-models]]
