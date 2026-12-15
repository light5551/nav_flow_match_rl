# Results

The final policy is evaluated in two categories of Isaac Lab USD scenes: simple scenes with sparse obstacles and wider passages, and complex scenes with denser obstacle layouts and narrower passages. The RL fine-tuning environment does not use these evaluation layouts.

## Success rate

| Evaluation scenes | Original FM policy | Hybrid SFT–RL policy | Improvement |
|---|---:|---:|---:|
| Simple | 49.0% | **71.5%** | +22.5 pp |
| Complex | 39.1% | **56.9%** | +17.8 pp |

The reported evaluation covers 1,000 episodes per scene category. The hybrid policy improves the success rate in both categories, including the complex scenes not encountered during RL fine-tuning.

## Training dynamics

The best result is obtained at the second SFT–RL iteration. Further iterations do not provide a comparable gain, so the second-iteration checkpoint is selected as the final model.

<figure markdown="span" class="project-figure">
  ![Success rate across training iterations](assets/images/sr_iterations.png)
  <figcaption>Success-rate dynamics across training iterations and RL checkpoints.</figcaption>
</figure>

## Takeaway

Reward-guided refinement in a simplified procedural environment transfers to more diverse evaluation scenes. The experiments are conducted in simulation; transfer to a physical robot and generalization to entirely new scenes remain to be validated.
