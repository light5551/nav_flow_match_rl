---
hide:
  - navigation
  - toc
---

# Flow Policy Fine-Tuning for Vision-Based Navigation via Reward-Guided Obstacle Avoidance

<p class="project-subtitle">A goal-conditioned visual navigation policy for a legged robot, combining Conditional Flow Matching with reward-guided reinforcement learning.</p>

<p class="project-authors"><strong>Sergey A. Glazunov · Maria V. Ryzhikh · Mark M. Zaslavskiy · Alexander A. Kozhukhov</strong><br>Saint Petersburg Electrotechnical University “LETI” · Moscow Institute of Physics and Technology</p>

<p class="project-links"><span class="paper-status">Code and paper coming soon.</span></p>

<nav class="section-nav" aria-label="Page sections">
  <a href="#overview">Overview</a>
  <a href="#pipeline">Pipeline</a>
  <a href="#method">Method</a>
  <a href="#results">Results</a>
  <a href="#citation">Citation</a>
</nav>

## Overview { #overview }

We present a vision-based navigation policy for a legged robot. Given an onboard RGB image and the relative pose of a goal, the policy generates a short sequence of high-level velocity commands. Visual features are extracted by a frozen DINOv2 encoder, and a fixed low-level locomotion controller executes the commands.

The training procedure combines supervised pretraining on expert demonstrations collected in Isaac Lab with iterative reinforcement-learning (RL) fine-tuning in a simplified procedural environment. Although RL fine-tuning uses only scenes with a single obstacle, the resulting policy improves navigation in more complex USD scenes that are not used to construct the RL environment.

<div class="quick-facts" markdown>

| Task | Goal-conditioned visual navigation |
|---|---|
| Generative policy | Conditional Flow Matching |
| Visual encoder | Frozen DINOv2 ViT-S/14 |
| Observation | 224 × 224 RGB image and relative goal pose |
| Action | Chunk of 20 high-level velocity commands |
| Training | Expert demonstrations followed by iterative SFT–RL refinement |

</div>

## Training pipeline { #pipeline }

The method alternates supervised fine-tuning (SFT), reinforcement-learning updates, and checkpoint evaluation. After each RL stage, the best checkpoint is selected and used as a reference for the next SFT stage. This cycle is repeated to refine the navigation policy while retaining behavior learned from expert demonstrations.

<figure markdown="span" class="project-figure project-figure-wide">
  ![Overall iterative training pipeline](assets/images/iterative_pipeline.png)
  <figcaption>Overall iterative training pipeline: expert demonstrations, supervised pretraining, RL fine-tuning, and checkpoint evaluation.</figcaption>
</figure>

## Method { #method }

### Policy inputs and action generation

The policy is conditioned on two inputs: an RGB image from the robot's onboard camera and a relative goal-pose vector \((\Delta x, \Delta y, \Delta \psi)\) expressed in the robot base frame. A frozen DINOv2 ViT-S/14 encoder extracts visual features from the image. The goal vector is mapped to a goal representation, while the scalar flow time is encoded separately. These condition representations are combined with the noisy action block and processed by the policy network to predict the conditional velocity field.

The policy models a sequence of \(K=20\) local-frame velocity commands,

\[
 a_{t:t+K-1} = (a_t, a_{t+1}, \ldots, a_{t+K-1}),
 \qquad a_{t+k}=(v_x,v_y,\omega_z).
\]

Starting from Gaussian noise, the model generates the action block by integrating a learned conditional velocity field. At execution time, only the first command is applied; the policy then receives a new observation and replans. A fixed pretrained locomotion controller handles gait stabilization and low-level actuator control for the ANYmal C robot.

### Expert demonstrations and supervised pretraining

Expert demonstrations are collected in 20 Isaac Lab scenes in USD format: 10 simple scenes with sparse obstacles and wider passages, and 10 complex scenes with denser obstacle layouts and narrower passages. An algorithmic autopilot based on Dijkstra routing constructs a shortest safe route and considers an alternative route. The alternative is admissible when its length satisfies

\[
 L_{\mathrm{alt}} - L_{\min} \leq \max(0.15L_{\min}, 1\,\mathrm{m}).
\]

When an alternative is admissible, it is selected with a probability of 0.5. This introduces different valid ways of passing the same obstacle into the demonstrations and makes the action distribution multimodal.

The demonstrations are used to train the policy with Conditional Flow Matching (CFM). For an expert action chunk \(a\), Gaussian noise \(\epsilon\), and an interpolation time \(\tau\), an intermediate sample is formed as

\[
 a_\tau = \tau a + (1-\tau)\epsilon.
\]

The model learns to predict the target transport velocity \(a-\epsilon\), transforming noise into an expert action chunk under the image and goal conditions. The SFT training process is illustrated below.

<figure markdown="span" class="project-figure">
  ![Conditional Flow Matching policy training during supervised pretraining](assets/images/sft_stage.png)
  <figcaption>Conditional Flow Matching training of the navigation policy during supervised pretraining (SFT).</figcaption>
</figure>

### Reinforcement-learning fine-tuning

After supervised pretraining, the policy is refined in a procedural environment with a flat surface and a single obstacle in each episode. The obstacle is randomly selected as a sphere or a cylinder; its properties and position are randomized together with the robot's initial pose and the goal position. The USD layouts used for final evaluation are not used to construct this RL environment.

The reward combines three signals: progress toward and arrival at the goal, obstacle avoidance and collision penalties, and action smoothness. This encourages the policy to reach the goal while avoiding collisions and abrupt changes in velocity commands.

A flow-matching policy defines its action distribution implicitly through the transport process, so the exact likelihood ratios required by standard PPO updates are not directly available. The RL stage therefore uses a surrogate update inspired by Flow Policy Optimization (FPO++), with an Asymmetric Simple Policy Optimization (ASPO) trust region. A consistency measure derived from the flow-matching objective is used to compare how well an action chunk agrees with the updated velocity field. A regularization term also constrains the RL actor relative to the current SFT policy.

### Iterative refinement and checkpoint selection

Each refinement cycle includes two complementary updates:

1. **RL fine-tuning:** the SFT policy is optimized using rewards from the procedural obstacle-avoidance environment, with regularization toward the current SFT policy.
2. **Supervised fine-tuning:** the policy is retrained on expert demonstrations, with a penalty that limits changes to the velocity field relative to the best RL checkpoint from the preceding cycle.

This mutual regularization allows reward-guided improvements while preserving useful behavior from the expert policy and previous RL updates. Later refinement cycles are shortened compared with the first cycle to reduce the additional training cost.

RL checkpoints are compared using a separate training-time validation procedure. Each checkpoint is evaluated on one USD validation scene using five independent random seeds, with 100 episodes per seed. The checkpoint with the highest mean success rate (SR) is selected as the reference for the next SFT stage and as a candidate for the final policy.

## Results { #results }

### RL training dynamics and checkpoint selection

The graph below shows the training-time validation success rate across RL checkpoints in four successive SFT–RL iterations. It is used to select the best checkpoint during training; it is **not** the final evaluation across the 20 USD scenes. For each checkpoint, validation consists of five seeds with 100 episodes per seed on one USD scene.

The highest validation SR is achieved in the **second iteration**. The subsequent iterations do not exceed this result, and their best observed SR values decrease. The second iteration is therefore selected as the final model. In other words, the graph explains why the pipeline uses two refinement iterations: further cycles did not produce a better checkpoint.

<figure markdown="span" class="project-figure project-figure-wide">
  ![Training-time success rate used for RL checkpoint selection across iterations](assets/images/sr_iterations.png)
  <figcaption>Training-time validation SR across RL checkpoints in four successive iterations. The graph supports checkpoint selection and the choice of the second iteration; it does not show the final 20-scene evaluation.</figcaption>
</figure>

### Final evaluation on USD scenes

The final evaluation is a separate experiment. The original FM policy and the selected hybrid SFT–RL policy are tested in all 20 USD scenes: 10 simple and 10 complex. Each scene contributes 100 episodes, giving 1,000 episodes per category and 2,000 episodes in total.

| Metric | Simple: original FM | Simple: hybrid SFT–RL | Complex: original FM | Complex: hybrid SFT–RL |
|---|---:|---:|---:|---:|
| **Success Rate (SR) ↑** | 49.0% | **71.5%** | 39.1% | **56.9%** |
| **SPL ↑** | 0.344 | **0.577** | 0.272 | **0.448** |
| **SCT ↑** | 0.199 | **0.347** | 0.157 | **0.268** |
| **Collision Rate (CR) ↓** | 49.0% | **28.5%** | 60.0% | **43.1%** |
| **Time-out Rate (TOR) ↓** | 2.0% | **0.0%** | 0.9% | **0.0%** |

The hybrid policy increases SR by **22.5 percentage points** in simple scenes and **17.8 percentage points** in complex scenes. It also improves path and time efficiency while reducing collisions and eliminating timeouts in the reported evaluation.

The results show that improvements obtained through RL in a simplified procedural environment transfer to more diverse simulated USD scenes. Transfer to a physical robot and generalization to entirely new scenes remain to be validated.

## Citation { #citation }

```bibtex
@article{glazunov2026flow,
  title   = {Flow Policy Fine-Tuning for Vision-Based Navigation via Reward-Guided Obstacle Avoidance},
  author  = {Glazunov, Sergey A. and Ryzhikh, Maria V. and Zaslavskiy, Mark M. and Kozhukhov, Alexander A.},
  year    = {2026},
  note    = {Publication details to be added}
}
```
