# Adaptive Article Structure

Use this fixed main structure. Add, remove, or rename lower-level subsections to match the paper type.

## Fixed main sections

1. **论文概述**: problem, motivation, contribution, principal result, applicability.
2. **背景与相关工作**: only context needed to understand the claimed difference.
3. **问题定义**: inputs, outputs, notation, assumptions, objective, evaluation setting.
4. **方法**: architecture, modules, formulas, Training, Inference, code mapping when available.
5. **实验**: setup, main results, ablations, generalization/robustness when evaluated.
6. **方法分析**: why it works, actual novelty, essential differences, key assumptions.
7. **局限性**: author-stated limitations and separately labeled analysis.
8. **启发与研究思考**: evidence-grounded follow-up questions and experiments.
9. **资料来源**: explain provenance policy; keep detailed records in `sources.yaml` and BibTeX.

## Add subsections by paper type

- **Theoretical ML**: theorem assumptions, proof strategy, bound interpretation, counterexamples.
- **Model architecture**: representations, module interfaces, scaling, compute/memory complexity.
- **Dataset/benchmark**: collection, annotation, splits, contamination, metrics, license, bias.
- **Systems/efficiency**: hardware/software stack, throughput, latency, memory, cost, failure modes.
- **Generative AI**: objective, conditioning, sampling/decoding, controllability, safety evaluation.
- **Agents/reasoning**: state, tools, planning, memory, feedback, trajectory evaluation.
- **RL**: MDP/POMDP, reward, policy/value representation, data regime, exploration, evaluation.
- **Robotics/Embodied AI**: embodiment, observation, action, control frequency, deployment, safety.
- **Safety/evaluation**: threat model, harm taxonomy, evaluator validity, coverage, mitigations.

## Section ownership

Keep one authoritative location for every technical detail. Architecture gives a concise end-to-end
flow; modules explain components; formulas define computation; Training and Inference own their
respective step sequences. Experiments interpret evidence without restating the entire method.
