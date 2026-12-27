# Muon & TurboQuant: Efficient Neural Image Retrieval

**CPU-native deep learning systems · Fall 2026**

A project exploring how to train a compact image encoder faster and store its learned embeddings more efficiently, without losing much retrieval quality.

## Results at a glance

| Training efficiency | Gallery memory | Retrieval quality |
| :--- | :--- | :--- |
| **2.06× faster** to an observed 10% P@10 with Muon vs. AdamW | **11.83× compression** with 2-bit TurboQuant vs. FP32 | **0.57 pp decrease** in the Muon model's P@10 at 2 bits vs. its own FP32 gallery |

P@10 (precision at 10) is the share of the ten retrieved images that match the query's class. The results describe a paired CPU experiment on CIFAR-100, not a general claim about every workload.

## Project overview

The project brings optimization and vector compression into one native Needle pipeline for neural image retrieval:

1. **Train:** compare Muon and AdamW when training a compact image encoder.
2. **Embed:** extract image features into an embedding gallery.
3. **Compress:** evaluate packed 2-bit and 4-bit TurboQuant representations.
4. **Retrieve:** measure precision and gallery storage to understand their trade-off.

We also explored CPU data-movement improvements to reduce training overhead.

## Technical focus

- Native deep learning systems and CPU efficiency
- Optimizer comparison: AdamW vs. Muon
- Vector quantization and packed embeddings
- Image retrieval quality and memory trade-offs

This work evaluates and adapts existing methods; it does not claim to introduce Muon or TurboQuant. Lower storage use alone does not prove lower query latency.

## References

- [CIFAR-100 benchmark](https://www.cs.toronto.edu/~kriz/cifar.html)
- [Muon implementation](https://github.com/KellerJordan/Muon)
- [TurboQuant](https://arxiv.org/abs/2504.19874)
- [AdamW](https://arxiv.org/abs/1711.05101)

## Authors & access

Feng Lin and Po-Hsien Wu.

This is a public project overview. The full implementation, experimental artifacts and source history remain private to respect [the course's code-sharing policy](https://dlsyscourse.org/project/). No homework solutions or implementation code are included here.

**Full implementation:** [Private source repository (access restricted)](https://github.com/Lyleeeeeeee/needle-muon-turboquant) — source code is not publicly accessible.

[Personal homepage](https://lyleeeeeeee.github.io/Feng-homepage/)
