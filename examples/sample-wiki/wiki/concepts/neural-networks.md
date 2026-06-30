---
type: concept
aliases: ["NN", "Neural Net"]
---

# Neural Networks

Computational models composed of layers of interconnected units ("neurons"), each
applying a weighted sum of its inputs followed by a non-linear activation. Stacking
layers lets the network represent increasingly abstract features of its input.

Training adjusts the weights to minimize a loss function. The gradient of the loss
with respect to every weight is computed by **backpropagation** — the reverse-mode
application of the chain rule that propagates error signals from the output layer
back through each hidden layer. An optimizer such as gradient descent then nudges
the weights in the direction that reduces the loss.

Neural networks are the foundation of [[entities/large-language-models]] and most
modern [[concepts/supervised-learning]] systems.

## Mentions in Sources
- [[sources/karpathy-llm-wiki-gist_a1b2c3]]: the agent pattern assumes a neural language model does the reasoning.

## Related Pages
- [[concepts/supervised-learning]]
- [[entities/large-language-models]]
