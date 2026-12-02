# AI Domain Checklist

Select only categories that the paper actually covers.

## Learning and theory

- Learning setting: supervised, self-supervised, unsupervised, online, transfer, meta-learning.
- Objective, regularization, optimization, convergence, generalization, uncertainty.
- Assumptions, theorem statements, proof ideas, tightness, empirical/theoretical gap.

## Models and representations

- Input/output representations, tokenization, encoders, decoders, fusion, memory, retrieval.
- Architecture, inductive bias, pretraining, adaptation, parameter/compute scaling.
- Generation, decoding, sampling, calibration, interpretability.

## Data and evaluation

- Dataset source, collection, consent/license, annotation, filtering, splits, contamination.
- Baselines, metrics, statistical uncertainty, evaluation validity, human evaluation.
- Generalization, robustness, fairness, safety, privacy, reproducibility.

## Domain-specific systems

- CV/video/3D: spatial/temporal representation, geometry, augmentation, test protocol.
- NLP/speech: token/audio representation, multilingual coverage, decoding, subjective metrics.
- Multimodal: alignment, fusion, modality imbalance, grounding, hallucination.
- RL/agents: state, action, reward, tools, planning, memory, exploration, trajectory metrics.
- Robotics/Embodied AI: embodiment, sensors, actions, policy, control loop, sim-to-real, deployment.
- AI systems: hardware, parallelism, serving, latency, throughput, memory, energy, cost.
- Safety: threat model, attack surface, misuse, evaluator, mitigation and residual risk.

## Code correspondence

Inspect model definitions, data loaders, training entry points, configuration, losses, inference,
evaluation, checkpoints, dependencies, licenses, and the exact commit. Map paper terminology to files,
classes, functions, and configuration keys. State when the implementation diverges from the paper.
