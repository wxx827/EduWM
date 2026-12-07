# EduWM-Bench

EduWM-Bench (Educational World Model Benchmark) is the evaluation framework proposed in Section 6 of
*EduWM: Educational World Models for Prediction, Simulation, and Decision-Making*. It defines four tasks that assess how a model represents future behavior, action
consequences, sequential dynamics, and the value of instructional actions. The four tasks are reported
separately; high performance on one task does not imply the others.

> Status: Section 7 of the technical report evaluates 21 model configurations across four public
> educational datasets (ASSISTments 09-10, ProgFeed, Eedi QATD-2k paired with MathDial, and
> ASSISTments RCT) under the EduWM-Bench protocol.

![EduWM-Bench](../figures/fig_eduwm_bench.jpg)

## Tasks

**Response Prediction (R).** Predict subsequent performance from existing learning records. In
knowledge tracing the target is usually the probability that the next response is correct; open-ended
tasks may also require predicting a specific incorrect option, program, or solution step. The task does
not require predicting the effects of actions that have not yet occurred.

**Action-Conditioned Prediction (A).** Predict post-action performance or state changes from the
learner's history, a candidate action, and a time interval, for example the next response after a
given hint type or review interval, or the environment state after a geometry construction step or a
program execution. Conditional prediction from observational data does not by itself estimate causal
intervention effects.

**Multi-step Dynamic Simulation (T).** Given an initial history and a future action sequence, generate
states or behaviors at several time points. Open-loop simulation, in which the model continues from its
own predictions, and closed-loop simulation, in which real feedback is received at every step, provide
different information and are reported separately. For rule-based task environments, the validity of
successive operations, state consistency and constraint satisfaction can also be checked.

**Decision Value (D).** Recommend teaching actions from learner states, objectives and candidate
actions, and assess their effects with an independent evaluation: a controlled environment with explicit
transition rules, historical data that satisfy the necessary identification assumptions, or a teaching
experiment. The same world model should not both predict action outcomes and assess the value of its
own policy.

| Evaluation Task | Input Information | Prediction or Decision Target | Primary Basis for Evaluation | Applicable Data |
|---|---|---|---|---|
| Response prediction (R) | Learning histories; items; task conditions | Response probability; specific answers; errors | Learners' actual subsequent responses | ASSISTments; EdNet; XES3G5M; Eedi |
| Action-conditioned prediction (A) | Historical information; instructional actions or task operations; time intervals | Post-action responses or states | Outcomes of observed actions; controlled execution or intervention references | ProgFeed; ASSISTments RCT; CausalML; executable environments |
| Multi-step dynamic simulation (T) | Initial state; action sequence; temporal conditions | Sequential states and behavioral trajectories | Reference trajectories; state constraints; sequential consistency | InterCode; ScienceWorld; DiscoveryWorld; controlled synthetic data |
| Decision value (D) | Learning states; candidate actions; instructional objectives | Instructional policy or action sequence | Independent simulation, reliable off-policy evaluation, or teaching experiments | Controlled simulators; data from instructional experiments with appropriate conditions |

> *Note.* Evaluation conditions differ across tasks. Listed resources provide a research basis but do not necessarily support every metric directly. In executable tasks, D primarily measures task-policy value, not real instructional effectiveness.

## Metrics

| Task | Main Metrics | Evaluation Focus | Experimental Requirements |
|---|---|---|---|
| R | AUC↑; NLL↓; Brier↓ | Response prediction and probability quality | Consistent history inputs and prediction positions |
| R | Error match rate↑; task accuracy↑ | Specific behaviors and error prediction | Corresponding real responses available |
| A | Conditional prediction error↓ | Outcomes following given actions | Explicit action types and outcomes |
| A | Error in action differences↓ | Predicted differences between actions | Controlled reference or suitable experimental evidence |
| T | Multi-step state error↓ | Sequential prediction accuracy | Explicit horizons and reference states |
| T | Trajectory consistency↑; constraint violations↓ | State changes and rule consistency | Distinguish open- and closed-loop settings |
| D | Cumulative return↑; relative policy value↑ | Effectiveness of instructional actions | Independent evaluation environments |
| D | Instructional cost↓; learning gain↑ | Outcomes and resource consumption | Explicit learning objectives and evaluation conditions |

> *Note.* Arrows indicate whether higher or lower metric values are preferable. Metrics from different tasks should not be merged into a composite score. Results from real teaching data, controlled simulations, and executable tasks should be reported separately. Learning gains must be measured using corresponding real learning outcomes; simulated rewards are not substitutes.

For response prediction, AUC measures discrimination between correct and incorrect responses, while
NLL and the Brier score measure probabilistic prediction quality:

$$\mathrm{Brier}=\frac{1}{N}\sum_{i=1}^{N}(\hat p_i-y_i)^2 .$$

Expected calibration error can be added to check agreement between predicted probabilities and observed
correctness rates. Generative models that do not output valid probabilities should state their output
form; textual answers should not be converted into uncalibrated probability scores.

For multi-step simulation over a horizon $H$, the mean state error is

$$\mathcal{E}_H=\frac{1}{H}\sum_{k=1}^{H}d(\hat{s}_{t+k},s_{t+k}),$$

where $\hat{s}_{t+k}$ and $s_{t+k}$ are predicted and reference states and $d$ is a task-specific
distance. When the internal states of real learners are not observable, observable response or behavior
trajectories are evaluated instead; a knowledge state inferred by one model is not used as ground truth.

## Experimental Settings

- **Data splits.** Use learner-based or temporal splits so that later responses and future feedback do
  not enter the input history. Check content overlap between training and test data when items, course
  resources or task templates repeat.
- **Simulation settings.** Fix initial states, action sequences and horizons, and state whether
  intermediate real observations are available to the model.
- **Baselines.** Response prediction can use knowledge tracing baselines such as BKT, DKT and AKT.
  Action-conditioned prediction should include a control predictor that ignores action information.
  Multi-step simulation can compare sequential state models, generative simulators and rule-based
  methods; decision-making can compare fixed-rule policies, model-based planners and model-assisted
  reinforcement learning. Not every model needs to perform every task, and no model should receive
  additional future information.
- **Off-policy evaluation.** Historical data support off-policy evaluation only when action coverage and
  the necessary identification conditions hold.
- **Reporting.** Report model versions, preprocessing, training data, random seeds and compute. For
  generative models, also report prompts, sampling settings and API cost. Open-ended tasks scored by
  automatic judges should report agreement with human judgments or executable feedback. Results from
  real teaching data, controlled simulations and executable tasks are reported separately, and learning
  gains are measured with real learning outcomes rather than simulated rewards.
