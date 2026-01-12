# Model Compression for Large Language Models (LLMs)

## Project Overview

Large Language Models (LLMs) achieve remarkable performance but suffer from extremely high computational, memory, and energy costs. As models scale to hundreds of millions or billions of parameters, efficient deployment becomes a critical challenge.

This project investigates **model compression techniques for LLMs**, combining a **state-of-the-art literature review** with a **practical implementation inspired by LLM-Sieve**. We focus on **task-aware pruning strategies** optimized using **Genetic Algorithms (GAs)**, aiming to reduce model size while preserving performance.

---

## Authors

- Ovia Chanemouganandam  
- **Raphael Marques Araujo**  
- Sandrine Daniel  
- Hannah-May Littiere  

**Program:** DIA 4 – ESILV  
**Academic Year:** 2025–2026  

---

## Objectives

- Understand the computational challenges of deploying large language models
- Study recent AI-based model compression techniques
- Implement an evolutionary pruning strategy for transformer-based models
- Analyze the trade-off between compression rate and performance degradation

---

## Studied Compression Techniques

### Attention Pruning for Fairness

This approach assumes that certain attention heads encode biased behaviors. By selectively pruning these heads, the model’s unfairness can be reduced while maintaining acceptable utility. The method formulates pruning as a combinatorial optimization problem and relies on surrogate models and simulated annealing to efficiently explore the search space.

---

### LLM-Sieve: Task-Specific Pruning

LLM-Sieve demonstrates that only a fraction of a model’s parameters are required for a given task. It combines:

- Task-specific low-rank projections
- Differentiated pruning levels across weight matrices
- Genetic Algorithms to optimize non-differentiable objectives

This approach enables substantial parameter reduction with minimal accuracy loss.

---

### Genetic Quantization-Aware Approximation (GQA-LUT)

GQA-LUT targets the quantization bottleneck caused by nonlinear operations in transformers. It uses a Genetic Algorithm to optimize piecewise-linear approximations that are robust to fixed-point quantization, significantly reducing hardware cost while preserving numerical accuracy.

---

### GeLaCo: Evolutionary Layer Merging

GeLaCo formulates transformer layer merging as an evolutionary search problem. Using Genetic Algorithms and similarity-based fitness metrics, it identifies optimal layer-collapse strategies that balance depth reduction and representation fidelity.

---

## Implemented Method

We implemented a **Genetic Algorithm–based pruning framework inspired by LLM-Sieve**.

### Pruning Strategy

- **Granularity:** weight matrices
- **Method:** magnitude-based pruning
- **Search space:** discrete pruning ratios per matrix


Each ratio represents the fraction of weights retained in a matrix.

---

### Evaluation Metric

Model performance is evaluated using **perplexity**, computed on a validation dataset. A hard constraint penalizes solutions that increase perplexity by more than 5%.

---

### Genetic Algorithm Pipeline

1. Population initialization (random and structured individuals)
2. Matrix-wise pruning and model reconstruction
3. Perplexity evaluation
4. Tournament selection
5. Uniform crossover
6. Mutation
7. Elitism and convergence

---

## Experimental Results

### Tiny GPT-2

- Immediate convergence of the Genetic Algorithm
- Up to **95% parameter pruning**
- Negligible change in perplexity

This experiment highlights the limitations of perplexity as a performance metric for very small models.

---

### GPT-2 (124M Parameters)

- Genetic Algorithm limited to three generations due to resource constraints
- Best solution achieved **10% pruning (~12 million parameters)**
- Minimal degradation in perplexity

Despite limited exploration, the results demonstrate the effectiveness of evolutionary pruning.

---

## Limitations

- High computational cost of fitness evaluation
- Limited number of generations for large models
- Perplexity alone is insufficient for evaluating small models
- No post-pruning fine-tuning applied

---

## Future Work

- Integrate surrogate models for faster fitness estimation
- Extend to multi-objective optimization (e.g. NSGA-II)
- Combine pruning with quantization
- Apply post-pruning fine-tuning
- Evaluate downstream task performance

---

## References

- Reda et al., *Task Specific Pruning with LLM-Sieve*, 2025  
- Dong et al., *Genetic Quantization-Aware Approximation*, 2025  
- Dasu et al., *Attention Pruning for Fairness*, 2025  
- Ponce et al., *GeLaCo: Evolutionary Layer Compression*, 2025


