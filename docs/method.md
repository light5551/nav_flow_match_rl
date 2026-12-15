# Method

The policy performs goal-conditioned visual navigation using two-level control. It receives a 224 × 224 RGB image and the relative goal pose, then generates a block of 20 high-level velocity commands. Only the first command is executed before the policy replans from a new observation; a fixed locomotion controller converts velocity commands into actuator targets.

## Two-stage training

### 1. Supervised pretraining

Expert demonstrations are collected in 20 USD scenes in Isaac Lab. An algorithmic autopilot uses Dijkstra-based routing to produce navigation trajectories. When a sufficiently similar alternative route is available, it is selected stochastically, so the demonstrations contain different valid ways to pass an obstacle.

The policy is trained with Conditional Flow Matching. A frozen DINOv2 ViT-S/14 encoder extracts visual features from the RGB image. These features are combined with an embedding of the relative goal pose and a noisy action block. The model learns the velocity field that transports Gaussian noise toward an expert action chunk.

<figure markdown="span" class="project-figure">
  ![Detailed supervised fine-tuning stage](assets/images/sft_stage.png)
  <figcaption>Detailed view of the supervised fine-tuning (SFT) stage. This figure is a separate project illustration.</figcaption>
</figure>

For an expert action block \(a\), Gaussian noise \(\epsilon\), and interpolation time \(\tau\), the noisy sample is

\[
a_\tau = \tau a + (1-\tau)\epsilon.
\]

The training target is the transport velocity \(a-\epsilon\).

### 2. Iterative RL fine-tuning

The pretrained policy is fine-tuned in a procedural environment with a flat surface and one randomized obstacle per episode (a sphere or a cylinder). The RL environment is intentionally simpler than the USD scenes used for final evaluation.

Each refinement cycle alternates an RL update and an SFT update. The RL objective is regularized toward the current SFT policy; the subsequent SFT update is regularized toward the best RL checkpoint. This bidirectional constraint helps preserve previously acquired behavior during refinement.

## Observation and action

The policy is conditioned on an onboard RGB image and the relative goal pose in the robot's base frame. Its action is a chunk of 20 local-frame velocity commands \((v_x, v_y, \omega_z)\). The high-level policy operates at 5 Hz, while the pretrained low-level locomotion controller stabilizes the robot's gait.
