# World Models for Intelligent Education: Prediction, Simulation, and Decision-Making

[Paper (PDF)](paper/World_Models_for_Intelligent_Education.pdf) · arXiv (link to be added) · [Hugging Face dataset](https://huggingface.co/datasets/your-org/EduWM) · [EduWM-Bench](benchmark/EduWM-Bench.md) · [References](REFERENCES.md)

This repository accompanies our survey on world models for intelligent education. It contains the paper, its figures, a categorized list of the studies compared in the paper, the data resources it reviews, and the task and metric definitions of EduWM-Bench.

<p align="center"><img src="figures/fig1_timeline.jpg" width="100%" alt="Development of world models and their applications in education"></p>

## Overview

World models learn internal representations of an environment and its dynamics, so that a system can predict what will happen, simulate interaction, and choose actions. Educational settings share these ingredients: a learner's knowledge changes over time and is only partly observable, instructional actions such as hints, explanations, and spaced practice change it, and classrooms involve several interacting participants. Knowledge tracing, POMDP-based tutoring, LLM-based student simulators, and multi-agent classrooms each address part of this problem, but they model different objects and are evaluated in different ways.

This survey organizes the work around three modeling targets (learners, learning tasks, and classroom interaction) and three uses (prediction, simulation, and decision-making). It reviews representative methods for learner dynamics modeling, educational simulators, and model-based instructional planning, compares 17 educational data resources, and proposes **EduWM-Bench**, an evaluation framework with four separately reported tasks: response prediction (R), action-conditioned prediction (A), multi-step dynamic simulation (T), and decision value (D).

<p align="center"><img src="figures/fig_framework.jpg" width="100%" alt="Unified analytical framework"></p>

Figure 2 of the paper places representative studies in this framework; the numbers in brackets refer to the [reference list](REFERENCES.md).

<p align="center"><img src="figures/fig2_representative_studies.png" width="100%" alt="Representative studies"></p>

## Contents

- [Repository Layout](#repository-layout)
- [World Model Foundations](#world-model-foundations)
- [Learning Process Prediction](#learning-process-prediction)
  - [Learner State and Behavior Prediction](#learner-state-and-behavior-prediction)
  - [Learning Dynamics Conditioned on Instructional Actions](#learning-dynamics-conditioned-on-instructional-actions)
  - [State and Outcome Prediction in Multimodal Learning Tasks](#state-and-outcome-prediction-in-multimodal-learning-tasks)
- [Instructional Process Simulation](#instructional-process-simulation)
  - [Learner Simulation Models](#learner-simulation-models)
  - [Instructional Interaction and Classroom Simulation](#instructional-interaction-and-classroom-simulation)
  - [Using Simulators for Training and Evaluation](#using-simulators-for-training-and-evaluation)
- [Instructional Decision-Making](#instructional-decision-making)
  - [Model-Based Instructional Planning](#model-based-instructional-planning)
  - [World Models and Instructional Policy Learning](#world-models-and-instructional-policy-learning)
  - [Continuous Instruction and Feedback-Driven Decisions](#continuous-instruction-and-feedback-driven-decisions)
- [Data and Evaluation](#data-and-evaluation)
  - [Educational Data Resources](#educational-data-resources)
- [EduWM-Bench](#eduwm-bench)
- [Citation](#citation)
- [License](#license)

## Repository Layout

```text
paper/        PDF of the technical report
figures/      figures of the paper
benchmark/    EduWM-Bench task definitions, metrics and reporting requirements
data/         machine-readable versions of the tables (CSV) and references.bib
REFERENCES.md numbered reference list of the paper (126 works)
```

The tables below follow the comparison tables of the paper. Years, sample sizes and results are as reported in the original papers; studies use different data splits and evaluation settings, so values in different rows are not directly comparable.

## World Model Foundations

- [World Models](https://arxiv.org/abs/1803.10122). David Ha, Jürgen Schmidhuber. *arXiv*, 2018.
- [Learning Latent Dynamics for Planning from Pixels](https://proceedings.mlr.press/v97/hafner19a.html). Danijar Hafner et al. *ICML*, 2019.
- [Dream to Control: Learning Behaviors by Latent Imagination](https://openreview.net/forum?id=S1lOTC4tDS). Danijar Hafner et al. *ICLR*, 2020.
- [Mastering Atari, Go, chess and shogi by planning with a learned model](https://doi.org/10.1038/s41586-020-03051-4). Julian Schrittwieser et al. *Nature*, 2020.
- [Mastering diverse control tasks through world models](https://doi.org/10.1038/s41586-025-08744-2). Danijar Hafner et al. *Nature*, 2025.
- [Genie: Generative Interactive Environments](https://proceedings.mlr.press/v235/bruce24a.html). Jake Bruce et al. *ICML*, 2024.
- [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985). Mahmoud Assran et al. *arXiv*, 2025.
- [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://doi.org/10.1145/3746449). Jingtao Ding et al. *ACM Computing Surveys*, 2025.
- [World model for robot learning: A comprehensive survey](https://doi.org/10.1177/02783649261488980). Bohan Hou et al. *The International Journal of Robotics Research*, 2026.

## Learning Process Prediction

### Learner State and Behavior Prediction

| Work | Year | Venue | Core method | Modeling content |
|---|---|---|---|---|
| **Probabilistic models and cognitive diagnosis** | | | | |
| [BKT](https://doi.org/10.1007/BF01099821) | 1994 | UMUAI | Hidden Markov model | Skill mastery probabilities and learning changes |
| [G-DINA](https://doi.org/10.1007/s11336-011-9207-7) | 2011 | Psychometrika | Generalized cognitive diagnosis model | Combinations of cognitive attributes and response performance |
| [NeuralCD](https://doi.org/10.1609/aaai.v34i04.6080) | 2020 | AAAI | Monotonicity-constrained neural network | Knowledge-concept mastery and response relationships |
| **Sequence modeling methods** | | | | |
| [DKT](https://proceedings.neurips.cc/paper_files/paper/2015/file/bac9162b47c56fc8a4d2a519803d51b3-Paper.pdf) | 2015 | NeurIPS | Recurrent neural network (RNN/LSTM) | Changes in knowledge states within response histories |
| [DKVMN](https://doi.org/10.1145/3038912.3052580) | 2017 | WWW | Dynamic key–value memory network | Knowledge concepts and changes in their mastery |
| [SAKT](https://files.eric.ed.gov/fulltext/ED599186.pdf) | 2019 | EDM | Self-attention mechanism | Historical interactions relevant to the target item |
| [AKT](https://doi.org/10.1145/3394486.3403282) | 2020 | KDD | Monotonic attention and Rasch-based item representations | Item differences and decay of historical influence |
| [simpleKT](https://openreview.net/forum?id=9HiGqC9C-KA) | 2023 | ICLR | Dot-product attention and item representations | Item differences and relationships within response sequences |
| [DTransformer](https://doi.org/10.1145/3543507.3583255) | 2023 | WWW | Hierarchical diagnostic Transformer; contrastive learning | Item-to-knowledge representations; stability of state diagnosis |
| **Learning fluctuations and uncertainty** | | | | |
| [FlucKT](https://doi.org/10.1609/aaai.v39i13.33562) | 2025 | AAAI | Temporal decomposition and attention network | Long-term learning trends and short-term fluctuations |
| [UKT](https://doi.org/10.1609/aaai.v39i27.35007) | 2025 | AAAI | Gaussian distribution representations and attention | Knowledge states and uncertainty in interactions |
| **Knowledge relationship modeling** | | | | |
| [DIKT](https://doi.org/10.1016/j.eswa.2025.129658) | 2026 | Expert Systems with Applications | Attention network and graph neural network | State changes at the item and knowledge-concept levels |
| [KT-DUSL](https://doi.org/10.5281/zenodo.21040060) | 2026 | EDM | Knowledge graph and subjective logic | Propagation of mastery and uncertainty between knowledge concepts |
| **Response behavior modeling** | | | | |
| [DACE](https://doi.org/10.1145/3736576) | 2025 | ACM TOIS | Information bottleneck and adversarial learning | Knowledge states affected by guessing and copying |
| [DFIKT](https://doi.org/10.1016/j.knosys.2026.115715) | 2026 | Knowledge-Based Systems | Behavioral feature encoding and gated fusion | Response records, time, attempts, and hint information |
| **Language-model-assisted prediction** | | | | |
| [OKT](https://doi.org/10.18653/v1/2022.emnlp-main.254) | 2022 | EMNLP | Knowledge-state-guided code generation | Open-ended program responses and errors |
| [CIKT](https://doi.org/10.18653/v1/2025.emnlp-main.975) | 2025 | EMNLP | Iterative collaboration between language models | Learner profiles and subsequent response performance |
| [IKT-EIA](https://doi.org/10.1016/j.knosys.2026.116071) | 2026 | Knowledge-Based Systems | Alignment of explicit semantics and implicit states | Semantic explanations of knowledge states and subsequent responses |
| [StatusKT](https://doi.org/10.18653/v1/2026.findings-acl.961) | 2026 | Findings of ACL | Language-model extraction of ability indicators | Ability performance in mathematical problem-solving |
| [MicroC-KT](https://doi.org/10.18653/v1/2026.acl-long.1182) | 2026 | ACL | Hypergraph-based group retrieval and language models | Individual histories and group response characteristics |

> *Note.* Methods are grouped by their primary modeling focus; categories are not mutually exclusive. Knowledge mastery is estimated by the models. Generated responses or explanations do not, by themselves, establish instructional effectiveness.

### Learning Dynamics Conditioned on Instructional Actions

| Work | Year | Venue | Main method | Research focus | Prediction target |
|---|---|---|---|---|---|
| **Instructional interventions** | | | | | |
| [Intervention-BKT](https://doi.org/10.1007/978-3-319-39583-8_20) | 2016 | ITS | Probabilistic transitions conditioned on interventions | Instructional interventions in ITSs | Knowledge mastery; response performance |
| [CtrKT](https://doi.org/10.1016/j.caeai.2024.100292) | 2024 | Computers and Education: Artificial Intelligence | State dynamics; test observations | Learning resources and instructional arrangements | Knowledge states; test performance |
| [Instructional POMDP](https://doi.org/10.1111/cogs.12290) | 2016 | Cognitive Science | Belief updates; sequential planning | Comparison of candidate instructional actions | Post-action instructional outcomes |
| **Time intervals and forgetting** | | | | | |
| [Half-Life Regression](https://doi.org/10.18653/v1/P16-1174) | 2016 | ACL | Personalized memory half-life | Review histories and intervals | Delayed recall; memory retention |
| [LPKT](https://doi.org/10.1145/3447548.3467237) | 2021 | KDD | Learning units; learning and forgetting gates | Response duration; unit differences; practice intervals | Knowledge updates and subsequent responses |
| [LefoKT](https://doi.org/10.1609/aaai.v39i27.34998) | 2025 | AAAI | Relative forgetting attention | Interaction distance; adaptation to long histories | Subsequent responses |
| [KVFKT](https://aclanthology.org/2025.coling-main.297/) | 2025 | COLING | Concept attention; forgetting curves | Response times and interaction intervals | Responses; state updates |
| [Tawatsuji and Yamamoto](https://doi.org/10.1007/s41237-026-00300-0) | 2026 | Behaviormetrika | Cognitive diagnosis; continuous dynamics | State evolution between observations | Knowledge states; responses |
| [Sha et al.](https://doi.org/10.1016/j.knosys.2025.114884) | 2026 | Knowledge-Based Systems | Decay-function replacement and ablation | Applicability of forgetting curves | Responses; forgetting |
| **Cross-period prediction and instructional effects** | | | | | |
| [Schuetze et al.](https://doi.org/10.1007/s40593-025-00508-3) | 2025 | IJAIED | Longitudinal evaluation of BKT and related models | Learning and forgetting across periods | Future learning performance |
| [Vanacore et al.](https://doi.org/10.5281/zenodo.21039738) | 2026 | EDM | Causal effects; heterogeneity analysis | On-demand tutoring in observational data | Intervention effects |
| [Ruan et al.](https://doi.org/10.1007/s10994-023-06423-9) | 2024 | Machine Learning | Reinforcement learning policy | Hints and support for real students | Learning gains; individual differences |

> *Note.* CtrKT uses psychological experiment/course data; Half-Life Regression uses language-learning records; KVFKT uses multiple KT datasets. POMDPs rely on assumptions about states and transitions. Long histories, continuous state estimation, temporal extrapolation, and open-loop prediction should be distinguished; time intervals are not equivalent to instructional interventions.

### State and Outcome Prediction in Multimodal Learning Tasks

| Work | Year | Venue | Task type | Main techniques | Evaluation focus |
|---|---|---|---|---|---|
| **Geometry understanding, solving, and tool execution** | | | | | |
| [UniGeo](https://doi.org/10.18653/v1/2022.emnlp-main.218) | 2022 | EMNLP | Geometry calculation/proof | Diagrams, text, expressions; sequence generation | Calculation/proof correctness |
| [Geoint-R1](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_Geoint-R1_Formalizing_Multimodal_Geometric_Reasoning_with_Dynamic_Auxiliary_Constructions_CVPR_2026_paper.html) | 2026 | CVPR | Formalized geometry reasoning | Diagram–text relationships; dynamic auxiliary construction | Reasoning and construction outcomes |
| [GGBench](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html) | 2026 | CVPR | Geometry generation benchmark | Multimodal problems; construction and generative reasoning | Geometry generation and reasoning |
| [Mouselinos et al.](https://doi.org/10.18653/v1/2024.findings-emnlp.360) | 2024 | Findings of EMNLP | Tool-interactive construction | Geometric operations; collaborative revision | Spatial relationships; construction solving |
| [GeoBuildBench](https://arxiv.org/abs/2605.13167) | 2026 | arXiv | Executable construction | Text, objects, constraints; programs and feedback | Executability; coverage; constraints |
| [Li et al.](https://ictmt17.org.uk/access-to-smp/) | 2026 | ICTMT | Instructional tool generation | Teaching objectives; GeoGebra and AI | Teacher assessments: precision and pedagogical suitability |
| **Science, programming, and instructional interaction** | | | | | |
| [ScienceWorld](https://doi.org/10.18653/v1/2022.emnlp-main.775) | 2022 | EMNLP | Science task environment | Objects, observations; rule execution and state updates | Task completion |
| [DiscoveryWorld](https://doi.org/10.52202/079017-0324) | 2024 | NeurIPS | Scientific discovery environment | Experimental objects, action histories; experimental feedback | Completion; process; knowledge discovery |
| [InterCode](https://doi.org/10.52202/075280-1035) | 2023 | NeurIPS | Interactive coding environment | Code execution; error feedback and subsequent actions | Interactive programming completion |
| [TutorGym](https://doi.org/10.1007/978-3-031-98420-4_26) | 2025 | AIED | Instructional agent testing | ITS step execution; student–tutor agent interaction | Agent behavior; instructional steps |
| **Learning processes and diagnosis** | | | | | |
| [ProgFeed](https://proceedings.mlr.press/v339/heickal26a.html) | 2026 | Proceedings of the Impactful and Responsible AI Systems for Education Workshop | Real-world programming learning | Code, tests, time; repeated submissions and feedback | Completion performance; feedback effects |
| [Yasir et al.](https://doi.org/10.18653/v1/2026.bea-1.56) | 2026 | BEA Workshop | Logic-step diagnosis | Knowledge graphs; step assessment and feedback | Diagnostic accuracy; feedback quality |

## Instructional Process Simulation

### Learner Simulation Models

| Work | Year | Venue | Student Information | Simulation Method | Simulated Content | Evaluation Method |
|---|---|---|---|---|---|---|
| **Cognitive rules and skill learning** | | | | | | |
| [SimStudent](https://doi.org/10.1007/s40593-014-0020-1) | 2015 | IJAIED | Examples; skill rules; feedback | Rule induction; learning from demonstrations; feedback-based revision | Problem-solving steps | Solution accuracy; tutor authoring |
| [AL simulated learner](https://doi.org/10.1007/s40593-025-00511-8) | 2025 | IJAIED | Materials; memory and induction mechanisms | Learning from materials; skill updating | Performance; skill changes | Real versus simulated learning outcomes |
| **Profiles and learning histories** | | | | | | |
| [Liu et al.](https://doi.org/10.18653/v1/2024.emnlp-main.37) | 2024 | EMNLP | Language proficiency; personality traits | Generation conditioned on cognitive and non-cognitive profiles | Dialogue in language learning | Profile consistency; scaffolding strategies of teachers |
| [TeachTune](https://doi.org/10.1145/3706598.3714054) | 2025 | CHI | Knowledge levels; student characteristics | Generation conditioned on profiles | Responses across learner types | Teacher assessments; profile consistency |
| [Classroom Simulacra](https://doi.org/10.1145/3706598.3713773) | 2025 | CHI | Learning histories; course materials | Generative simulation; iterative reflection | Online learning behavior | Real records; correctness and inter-student correlation |
| [Who Am I?](https://doi.org/10.18653/2026.emnlp-main.415) | 2026 | EMNLP | Real responses and tutoring histories | Reinforcement learning of profile generator and simulator | Each student's subsequent dialogue | Prediction conditioned on history; comparison with real responses |
| **Cognitive differences and responsiveness to guidance** | | | | | | |
| [Wu et al.](https://doi.org/10.18653/v1/2025.acl-long.488) | 2025 | ACL | Knowledge graphs; solution histories | Cognitive constraints; iterative revision | Programs with typical errors | Cognitive and behavioral comparison of programs |
| [Que et al.](https://doi.org/10.18653/v1/2026.findings-acl.302) | 2026 | Findings of ACL | Cognitive diagnosis of students and LLMs | Ability alignment; model selection | Responses conditioned on ability | Same-item diagnosis; bias by ability level |
| [CPT-Agent](https://doi.org/10.18653/v1/2026.acl-long.846) | 2026 | ACL | Writing ability; cognitive traits; revision histories | Cognitive development; structured memory | Writing; revision after feedback | Automatic and human evaluation; revisions |
| [StudentSim](https://arxiv.org/abs/2609.01591) | 2026 | arXiv | Individual histories; tutor guidance | Shared training; individual adaptation | Answers; behavior after guidance | Individual records; post-guidance responses |
| [HACHIMI-II](https://arxiv.org/abs/2610.19654) | 2026 preprint | arXiv | Individual histories; current task state | Learner-state inference; behavioral constraints | Specific errors in answers and dialogues | Three response datasets; two dialogue datasets; ability distributions and error reproduction |
| **Simulation quality evaluation** | | | | | | |
| [Nguyen and Cao](https://doi.org/10.1007/s10956-026-10333-5) | 2026 | Journal of Science Education and Technology | Grade level; science content; activity | Conditional prompting; response generation | Open-ended science ideas | Grade appropriateness; knowledge scope |
| [Scarlatos et al.](https://doi.org/10.18653/v1/2026.acl-long.1960) | 2026 | ACL | Real tutoring dialogues; behaviors | Comparing prompting, fine-tuning, and preference optimization | Responses in mathematics tutoring | Authentic math dialogues; linguistic, behavioral, and cognitive dimensions |

### Instructional Interaction and Classroom Simulation

| Work | Year | Venue | Participants | Form of Interaction | Research Purpose | Evaluation Method |
|---|---|---|---|---|---|---|
| **Instructional interaction and collaborative learning** | | | | | | |
| [SimClass](https://doi.org/10.18653/v1/2025.naacl-long.520) | 2025 | NAACL | Teacher/student roles; real users | Role and activity control; multi-agent dialogue | Online classroom interaction | User experiments in two courses; interaction analysis |
| [MAIC](https://doi.org/10.1007/s11390-025-6000-0) | 2026 | Journal of Computer Science and Technology | AI teachers, assistants, peers; real students | Course generation; profiles; classroom collaboration | Personalized online instruction | Course pilots; learning behavior |
| [SAGE](https://doi.org/10.1609/aaai.v40i48.42120) | 2026 | AAAI | Planning/dialogue agents; real students | Scenario planning; real-time dialogue | Structured collaborative problem solving | Simulation evaluation; real-student study |
| [Be My Mate](https://doi.org/10.18653/v1/2024.inlg-demos.1) | 2024 | INLG (Demo) | Real students; virtual peers | Message updates; conditional dialogue | Online collaboration | System demonstration; preliminary functions |
| [PEERS](https://doi.org/10.18653/v1/2025.acl-srw.66) | 2025 | ACL (SRW) | Teacher/student agents | ABM + LLM + BKT | Peer-teaching simulation | Role performance; appropriateness of dialogue (preliminary) |
| [AgentSchool](https://arxiv.org/abs/2605.30144) | 2026 | arXiv | Teacher/student agents; social roles | Cognitive, misconception, and group-relation updates | Classroom and group simulation | Simulated cognitive trajectories and group interaction |
| [Hao et al.](https://doi.org/10.1016/j.compedu.2025.105472) | 2026 | Computers & Education | Real students; AI teachers and students | Multi-role interaction; sequence analysis | Personalized learning; collaborative regulation | Behavior and performance in actual courses |
| **Teacher training and instructional evaluation** | | | | | | |
| [SENEM-AI](https://doi.org/10.1016/j.softx.2025.102278) | 2025 | SoftwareX | Teachers; virtual students | 3D scenes; role traits; real-time questions | Instructional expression; classroom response | Preliminary usability and experience |
| [AI-ClassSims](https://doi.org/10.1109/ietc69527.2026.11568604) | 2026 | IETC | Teachers; multiple virtual students | Role memory; interaction; real-time feedback | Teacher skill practice | Technical testing; no controlled effectiveness trial |
| [MAMS](https://doi.org/10.1177/07356331261494349) | 2026 | Journal of Educational Computing Research | Preservice teachers; virtual students; coaching agents | Standardized challenges; interactive guidance | Mathematics teaching practice | 64 preservice teachers; behavioral analysis |
| [Dai et al.](https://doi.org/10.1016/j.learninstruc.2026.102381) | 2026 | Learning and Instruction | Preservice teachers; AI students | VR dialogue; nonverbal feedback | Dialogic teaching; teacher emotions | 22 preservice teachers; mixed methods |
| [EducationQ](https://doi.org/10.18653/v1/2025.acl-long.1576) | 2025 | ACL | Teaching, learning, and evaluation agents | Dynamic dialogue; multi-role evaluation | LLM teaching assessment | Multiple subjects; expert and automatic assessment |

### Using Simulators for Training and Evaluation

| Work | Year | Venue | Simulation Environment | Application | Evaluation Content |
|---|---|---|---|---|---|
| **Instructional model training and agent testing** | | | | | |
| [Dinucu-Jianu et al.](https://doi.org/10.18653/v1/2025.emnlp-main.15) | 2025 | EMNLP | Generative student–tutor dialogue | Pedagogical-quality rewards; tutor RL | Pedagogical quality; student problem solving |
| [StudentSim](https://arxiv.org/abs/2609.01591) | 2026 | arXiv | Individualized student interaction | Training tutors with simulated feedback | Behavioral fidelity; responsiveness to guidance; chess expert assessment |
| [Kadam et al.](https://doi.org/10.1016/j.simpat.2026.103316) | 2026 | Simulation Modelling Practice and Theory | IRT and assumed remediation effects | Controlled comparison of policies | Efficiency; time to mastery; stability; cost |
| [TutorGym](https://doi.org/10.1007/978-3-031-98420-4_26) | 2025 | AIED | Existing ITS and step feedback | Testing student/tutor agents | Step correctness; hint quality; learning curves |
| [TRAVER / DICT](https://doi.org/10.18653/v1/2025.findings-acl.642) | 2025 | Findings of ACL | Programming students; KT and turn-level verification | Tutor training and interactive testing | Task completion; guidance success rate |
| **Instructional evaluation and simulation quality** | | | | | |
| [MathTutorBench](https://doi.org/10.18653/v1/2025.emnlp-main.11) | 2025 | EMNLP | Tutoring dialogue; reward models | Open-ended tutoring evaluation | Strategy; response; multi-turn performance |
| [EducationQ](https://doi.org/10.18653/v1/2025.acl-long.1576) | 2025 | ACL | Teaching, learning, and evaluation agents | Teaching dialogue evaluation | Questioning; feedback; strategy quality |
| [Scarlatos et al.](https://doi.org/10.18653/v1/2026.acl-long.1960) | 2026 | ACL | Real mathematics dialogues; simulated responses | Comparing prompting, fine-tuning, and preference optimization | Linguistic, behavioral, and cognitive consistency |
| [StudentSimEval](https://arxiv.org/abs/2609.01591) | 2026 | arXiv | Individual records and post-guidance responses | Student simulator comparison | Individual fidelity; responsiveness to guidance |
| [Ion and Collins-Thompson](https://doi.org/10.1145/3774398.3811608) | 2026 | L@S | Real and generated tutoring dialogues | Diagnosis of simulated data distributions | Linguistic, cognitive, and joint distributions |
| [Li et al.](https://doi.org/10.58459/icce.2025.6066) | 2025 | ICCE | Real and generated one-to-one dialogues | Authenticity of interaction structure | IRF coding; epistemic network analysis |

> *Note.* Environments in the upper group are used to train or test instructional agents; those in the lower group evaluate instructional quality or the simulators themselves. StudentSim and StudentSimEval come from the same study and correspond to its training use and its evaluation protocol, respectively. MathTutorBench and EducationQ evaluate tutors rather than student simulators.

## Instructional Decision-Making

### Model-Based Instructional Planning

| Work | Year | Venue | Learner Model | Planning Method | Instructional Objective |
|---|---|---|---|---|---|
| **Learning dynamics and instructional arrangements** | | | | | |
| [Rafferty et al.](https://doi.org/10.1111/cogs.12290) | 2016 | Cognitive Science | Belief states; action transitions | POMDP; approximate planning | Concept mastery; instructional efficiency |
| [Intervention-BKT](https://doi.org/10.1007/978-3-319-39583-8_20) | 2016 | ITS | Knowledge states conditioned on interventions | State-transition prediction | Post-intervention performance; not a complete planner |
| [CtrKT](https://doi.org/10.1016/j.caeai.2024.100292) | 2024 | Computers and Education: Artificial Intelligence | State dynamics; assessment observations | State-space model; control analysis | Resources and instructional arrangements |
| [Half-Life Regression](https://doi.org/10.18653/v1/P16-1174) | 2016 | ACL | Individual memory retention | Half-life prediction | Review arrangements; not optimal scheduling |
| **Knowledge structure, pathways, and content generation** | | | | | |
| [Vu et al.](https://doi.org/10.18653/v1/2025.bea-1.53) | 2025 | BEA Workshop | IRT ability; difficulty; prerequisite graphs | Knowledge-structure constraints | Prerequisites; topic sequencing |
| [EduPlanner](https://doi.org/10.1109/tlt.2025.3561332) | 2025 | IEEE TLT | Ability characteristics; skill trees | Multi-agent generation, evaluation, and optimization | Personalized instructional content |
| [Pxplore](https://doi.org/10.1145/3774904.3792245) | 2026 | WWW | States and individual objectives | Reward modeling; policy optimization | Learning path selection |
| [LearnerCoMPASS](https://doi.org/10.18653/v1/2026.acl-long.408) | 2026 | ACL | Dynamic cognitive diagnosis; knowledge graphs | Model fusion; constrained pathway planning | Personalized knowledge paths |
| [Goslen et al.](https://doi.org/10.1007/s40593-024-00421-1) | 2025 | IJAIED | Action histories and prior goals | LLM plan generation | Predicting subsequent task plans |
| [PathBuilder](https://doi.org/10.18653/v1/2026.acl-demo.50) | 2026 | ACL (Demo) | Diagnostic results; curricula and resources | RAG; evaluation and quality checking | Content arrangements driven by diagnosis |
| [PersonaPath](https://doi.org/10.18653/2026.aacl-long.154) | 2026 | IJCNLP-AACL | Profiles; mastery; prerequisite graphs | Knowledge-hierarchy path generation | Path validity and individual adaptation |

### World Models and Instructional Policy Learning

| Work | Year | Venue | Policy Method | Training Environment | Optimization Objective | Evaluation Metrics/Content |
|---|---|---|---|---|---|---|
| **Historical data and real instruction** | | | | | | |
| [Zhou et al.](https://doi.org/10.1007/s40593-021-00269-9) | 2022 | IJAIED | Offline hierarchical RL | Instructional logs; state/reward estimates | Question- and step-level decisions | Real classroom learning performance |
| [Ruan et al.](https://doi.org/10.1007/s10994-023-06423-9) | 2024 | Machine Learning | Deep RL | Real student interactions and feedback | Personalization of instructional support | Post-test minus pre-test; NLG |
| [Alam et al.](https://doi.org/10.5281/zenodo.12729806) | 2024 | EDM | Deep RL | Logic tutor; responses and feedback | Less practice; maintained performance | NLG; LE; tutor time |
| [DCQN](https://doi.org/10.1016/j.knosys.2023.111242) | 2024 | Knowledge-Based Systems | Doubly constrained offline Q-learning | Historical paths; education/offline RL data | Returns; limiting out-of-distribution errors | Path recommendation; offline policy evaluation |
| [Gao et al.](https://doi.org/10.1609/aaai.v38i11.29102) | 2024 | AAAI | Off-policy evaluation; subgroup selection | Historical logs; initial records of new students | Matching of individualized policies | NLG; policy value estimation errors |
| **Simulation training and policy evaluation** | | | | | | |
| [Kadam et al.](https://doi.org/10.1016/j.simpat.2026.103316) | 2026 | Simulation Modelling Practice and Theory | DQN / PPO / PETS / MBPO | Simulation of assumed learning dynamics | Mastery efficiency; cost; stability | Efficiency; time to mastery; cost |
| [StudentSim](https://arxiv.org/abs/2609.01591) | 2026 | arXiv | Tutor RL assisted by simulated feedback | Pooled StudentSim simulator as reward model | Accurate and personalized guidance | Expert human assessment |
| [Che et al.](https://doi.org/10.1038/s41598-025-29892-5) | 2026 | Scientific Reports | PPO | Semantic and simulated cognitive behavior | Cumulative rewards | Mean/median reward; feature ablation |
| **Tutoring dialogue and reward design** | | | | | | |
| [Dinucu-Jianu et al.](https://doi.org/10.18653/v1/2025.emnlp-main.15) | 2025 | EMNLP | Simulated-interaction RL | Student–tutor dialogues | Pedagogical quality; solution rate | Δsolve rate; leaked solutions |
| [PEARL](https://arxiv.org/abs/2605.29582) | 2026 | arXiv | Multi-objective RL | Controllable students; generated rewards | Correctness; teaching quality; turns | Pedagogical score; teacher preference; rounds |
| [Eduardo](https://arxiv.org/abs/2610.06446) | 2026 | arXiv | Multi-turn RL; reward gating | Simulated students; near-transfer testing | Transfer problem solving; prevent answer leakage | Δtransfer; leakage; pedagogical/factual metrics |

### Continuous Instruction and Feedback-Driven Decisions

| Work | Year | Venue | Research Population | Adaptation Method | Evaluation Method | Main Results/Findings |
|---|---|---|---|---|---|---|
| **Feedback and policy methods** | | | | | | |
| BKT; instructional POMDP [[10]](https://doi.org/10.1007/BF01099821), [[13]](https://doi.org/10.1111/cogs.12290) | 1994; 2016 | UMUAI; Cognitive Science | Response and assessment records | BKT state updates; POMDP replanning | State prediction; concept-learning planning | Feedback updates beliefs and subsequent actions |
| [Gao et al.](https://doi.org/10.1609/aaai.v38i11.29102) | 2024 | AAAI | Real ITS learning records | Matching subgroup policies using early feedback | Off-policy evaluation; NLG comparison | Subgroup selection outperformed uniform selection (as reported) |
| [Che et al.](https://doi.org/10.1038/s41598-025-29892-5) | 2026 | Scientific Reports | Simulated learners in language training | PPO with semantic and cognitive feedback | Reward comparisons; cognitive feature ablation | Mean 6.563; without cognitive features 5.213; repeated rules 6.564 |
| **Real instructional experiments** | | | | | | |
| [Matayoshi et al.](https://doi.org/10.5281/zenodo.15698758) | 2025 | JEDM | Records of mastery learning in ALEKS | Higher versus lower mastery thresholds | Randomized A/B; delayed retention | Less forgetting at higher threshold; difference diminished over time |
| [Tithi et al.](https://arxiv.org/abs/2602.07308) | 2026 | arXiv | 113 students; logic ITS | Scaffolding selection by BKT or DRL | Nonadaptive control; post-test score | BKT 72.3; DRL 72.5; control 65.7 |
| [Suen and Hung](https://doi.org/10.1109/tlt.2026.3693864) | 2026 | IEEE TLT | 204 adults; oral presentations | Multimodal diagnosis; generated feedback and practice | 30-day pre/post-test; seven-dimension BARS | Cohen's d=0.39–0.90; no randomized control |
| [Vanzo et al.](https://doi.org/10.18653/v1/2025.acl-long.1502) | 2025 | ACL | Four classes; English learning | Interactive questioning and guidance with GPT-4 | Randomization within classes; standard homework control | Higher satisfaction and intention to continue; gains varied by class |
| [Sibley et al.](https://doi.org/10.1016/j.caeo.2026.100420) | 2026 | Computers and Education Open | 132 students in second grade | Difficulty adapted to mastery estimates | Randomized control; 30-minute training | No significant group differences in learning, load, or experience |
| [Tutor CoPilot](https://arxiv.org/abs/2410.03017v3) | 2026 revised preprint | arXiv | 783 tutors; 1,013 students | Real-time suggestions to human tutors | Tutor randomization; 4,136 sessions | Unconditional final quiz pass rate +4.0 percentage points; SE=1.5 percentage points |
| [Kestin et al.](https://doi.org/10.1038/s41598-025-97652-6) | 2025 | Scientific Reports | 194 university physics students | AI tutoring designed around teaching principles | Randomized two-week crossover; active learning as control | Post-test medians 4.5 vs. 3.5; valid observations 142 vs. 174 |
| [Bastani et al.](https://doi.org/10.1073/pnas.2422633122) | 2025 | PNAS | Nearly 1,000 high-school math students | GPT Base vs. constrained GPT Tutor | Class-level randomization; no-AI control; unassisted test | GPT Base unassisted score 17% lower than control; GPT Tutor not significantly different |
| **Participatory design, longitudinal and causal research** | | | | | | |
| [Ko and Hughes](https://doi.org/10.1016/j.caeai.2026.100560) | 2026 | Computers and Education: Artificial Intelligence | Community college students and instructors | Feedback on confidence and external help; prototype revision | Participatory design and interviews | Need for interpretability and user involvement; not an effectiveness trial |
| [Schuetze et al.](https://doi.org/10.1007/s40593-025-00508-3) | 2025 | IJAIED | Real longitudinal learning data | Prediction across sessions using BKT and other models | Retrospective fit; temporal split | Temporal extrapolation failed to reproduce spacing effects |
| [Vanacore et al.](https://doi.org/10.5281/zenodo.21039738) | 2026 | EDM | Over 5,000 mathematics tutoring sessions | State estimates; analysis of on-demand tutoring effects | Observational data; doubly robust causal forests | Next question about +4 percentage points; next skill about +3 percentage points |

> *Note.* The additional experiments have different controls and their effect magnitudes should not be compared across studies. Tutor CoPilot's sample and session counts follow the v3 full text; SE denotes standard error. Kestin et al. report post-test medians, and observation counts are not numbers of distinct students. Bastani et al.'s 17% is a relative decrease, not percentage points. Che et al. report simulated rewards, and PPO did not outperform repeated rules. Tithi et al. is a preprint; means follow Table 2, whereas group counts differ between Tables 1 and 2 (total N=113 in both). BARS denotes a behaviorally anchored rating scale. An uncontrolled pre/post-test cannot establish causality on its own. Vanacore et al. report model-adjusted session effects, contingent on identification assumptions, in percentage points.

## Data and Evaluation

### Educational Data Resources

| Work | Year | Venue | Learner or Task Scale | Data Content | Main Research Use |
|---|---|---|---|---|---|
| **Learning behavior and knowledge tracing data** | | | | | |
| [ASSISTments](https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010) | 2009–2010 | Web resource | 4,217 students; 346,860 records | Responses; knowledge tags; hints; attempt counts | Knowledge state and response prediction |
| [EdNet](https://doi.org/10.1007/978-3-030-52240-7_13) | 2020 | AIED | Approx. 298,000 students; 131 million KT4 action records | Responses; course activities; timestamps | Learning behavior and sequential prediction |
| [XES3G5M](https://doi.org/10.52202/075280-1429) | 2023 | NeurIPS | 18,066 students; approx. 5.55 million interactions | Chinese items; explanations; knowledge concept tree | Knowledge tracing enhanced by semantics |
| [OULAD](https://doi.org/10.1038/sdata.2017.171) | 2017 | Scientific Data | 28,785 students; 32,593 registrations | Courses; grades; daily access records | Course performance and behavior prediction |
| [MOOCCubeX](https://doi.org/10.1145/3459637.3482010) | 2021 | CIKM | Approx. 3.33 million learners; over 296 million behaviors | Courses; videos; exercises; knowledge relations | Learning resource and behavior modeling |
| [Duolingo SLAM](https://doi.org/10.18653/v1/W18-0506) | 2018 | BEA Workshop | Approx. 6,400 learners; over 7.1 million word-level observations | Word errors; exercise types; learning time | Language learning and memory modeling |
| **Instructional dialogue and learning feedback data** | | | | | |
| [MathDial](https://doi.org/10.18653/v1/2023.findings-emnlp.372) | 2023 | Findings of EMNLP | 2,861 tutoring dialogues | Human teachers and simulated students | Teaching behavior and response generation |
| [Eedi QATD-2k](https://huggingface.co/datasets/Eedi/Question-Anchored-Tutoring-Dialogues-2k) | 2025 | Hugging Face | 1,971 tutoring interventions; 68,717 messages | Authentic teacher–student dialogue; items; teaching behavior | Student behavior and instructional interaction simulation |
| [ProgFeed](https://proceedings.mlr.press/v339/heickal26a.html) | 2026 | Proceedings of the Impactful and Responsible AI Systems for Education Workshop | 215 students; 6,693 code submissions | Programs; tests; feedback; timestamps | Prediction of post-feedback behavior |
| **Instructional experimental data** | | | | | |
| [ASSISTments RCT](https://doi.org/10.1145/2876034.2893409) | 2016 | L@S | 22 randomized experiments; 8,297 students | Instructional conditions; assignment to interventions; outcomes | Evaluation of intervention effects |
| [CausalML](https://arxiv.org/abs/2208.12610) | 2022 | arXiv | Real data and controlled synthetic data | Responses; curriculum actions; knowledge variables | Causal analysis; prediction conditioned on actions |
| **Interactive tasks and execution environments** | | | | | |
| [ScienceWorld](https://doi.org/10.18653/v1/2022.emnlp-main.775) | 2022 | EMNLP | 30 task types; 7,200 parameter variations | Science operations; environment states; feedback | Sequential task simulation |
| [DiscoveryWorld](https://doi.org/10.52202/079017-0324) | 2024 | NeurIPS | 120 tasks; eight themes | Experimental actions; observations; task outcomes | Multi-step exploration and state prediction |
| [InterCode](https://doi.org/10.52202/075280-1035) | 2023 | NeurIPS | Bash and SQL interactive tasks | Code execution; outputs; errors | Program operations and outcome prediction |
| [TutorGym](https://doi.org/10.1007/978-3-031-98420-4_26) | 2025 | AIED | 223 instructional domains | Instructional steps; interface states; feedback | Interactive evaluation of teaching agents |
| [GGBench](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html) | 2026 | CVPR | 1,411 construction questions | Geometry figures; reasoning; construction steps | Multimodal reasoning in geometry |
| [GeoBuildBench](https://arxiv.org/abs/2605.13167) | 2026 | arXiv | 489 Chinese construction questions | Construction programs; figures; constraints | Executable geometric state verification |

> *Note.* Dataset scales are not directly comparable as data collection, public versions, and units of measurement differ. EdNet's size refers to KT4 action records. CausalML includes real and synthetic data of different kinds. MathDial student responses are simulated; outcomes in ScienceWorld and similar environments are not equivalent to actual learning gains.

Other data infrastructure discussed in the paper:

- [DataShop: A Data Repository and Analysis Service for the Learning Science Community (Interactive Event)](https://doi.org/10.1007/978-3-642-21869-9_129). John C. Stamper et al. *AIED*, 2011.
- [Data and Competitions](https://www.eedi.com/data-and-competitions). Eedi. *Web resource*, n.d.
- [E-TRIALS: Empowering Data-Driven Decisions to Enhance Computer-Based Learning Platforms](https://arxiv.org/abs/2502.10545). Abubakir Siedahmed et al. *arXiv*, 2025.

### Evaluation of Educational and General World Models

- [pyKT: A Python Library to Benchmark Deep Learning based Knowledge Tracing Models](https://doi.org/10.52202/068431-1347). Zitao Liu et al. *NeurIPS*, 2022.
- [Simulated Students in Tutoring Dialogues: Substance or Illusion?](https://doi.org/10.18653/v1/2026.acl-long.1960). Alexander Scarlatos et al. *ACL*, 2026.
- [WorldModelBench: Judging Video Generation Models As World Models](https://doi.org/10.52202/085713-1834). Dacheng Li et al. *NeurIPS*, 2025.
- [Benchmarking World-Model Learning with Environment-Level Queries](https://proceedings.mlr.press/v306/warrier26a.html). Archana Warrier et al. *ICML*, 2026.
- [CivWorldBench: Evaluating Language World Models in Structured Multi-Agent Sandbox Worlds](https://arxiv.org/abs/2610.16450). Ang Li et al. *arXiv*, 2026.
- [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html). Chuan Guo et al. *ICML*, 2017.
- [Doubly Robust Off-policy Value Evaluation for Reinforcement Learning](https://proceedings.mlr.press/v48/jiang16.html). Nan Jiang, Lihong Li. *ICML*, 2016.

## EduWM-Bench

EduWM-Bench separates four capabilities that are often reported together. A model that predicts the next response well may still fail to distinguish the effects of different hints, and a simulator that produces fluent dialogue may drift away from real learners over a long rollout. The four tasks are therefore reported separately, without a composite score.

<p align="center"><img src="figures/fig_eduwm_bench.jpg" width="100%" alt="EduWM-Bench"></p>

| Evaluation Task | Input Information | Prediction or Decision Target | Primary Basis for Evaluation | Applicable Data |
|---|---|---|---|---|
| Response prediction (R) | Learning histories; items; task conditions | Response probability; specific answers; errors | Learners' actual subsequent responses | ASSISTments; EdNet; XES3G5M; Eedi |
| Action-conditioned prediction (A) | Historical information; instructional actions or task operations; time intervals | Post-action responses or states | Outcomes of observed actions; controlled execution or intervention references | ProgFeed; ASSISTments RCT; CausalML; executable environments |
| Multi-step dynamic simulation (T) | Initial state; action sequence; temporal conditions | Sequential states and behavioral trajectories | Reference trajectories; state constraints; sequential consistency | InterCode; ScienceWorld; DiscoveryWorld; controlled synthetic data |
| Decision value (D) | Learning states; candidate actions; instructional objectives | Teaching policy or action sequence | Independent simulation, reliable off-policy evaluation, or teaching experiments | Controlled simulators; data from instructional experiments with appropriate conditions |

> *Note.* Evaluation conditions differ across tasks. Listed resources provide a research basis but do not necessarily support every metric directly. In executable tasks, D primarily measures task-policy value, not real instructional effectiveness.

Metrics, data-split rules and reporting requirements are given in [benchmark/EduWM-Bench.md](benchmark/EduWM-Bench.md). EduWM-Bench is currently a task and protocol definition; reference implementations and baseline results have not been released yet.

## Citation

If you find this survey useful, please cite:

```bibtex
@techreport{wei2026worldmodels,
  title       = {World Models for Intelligent Education: Prediction, Simulation, and Decision-Making},
  author      = {Wei, Jingxuan and Zhu, Junnan and Yu, Bihui and Wu, Xiaoming and Wang, Jiaxing and Dai, Xijun and Zou, Mingqi and Tian, Lixu and Liu, Yuwen and Sun, Linzhuang and He, Honghao and Tan, Cheng and Li, Siyuan and Xu, Yuhang and Dong, Jie and Liao, Yanghaoyu and Ji, Ruolin and Tan, Song and Kong, Hanlin},
  institution = {Qilu University of Technology (Shandong Academy of Sciences) and National Supercomputing Center in Jinan and University of Chinese Academy of Sciences and Tencent},
  type        = {Technical Report},
  year        = {2026},
  month       = nov
}
```

## Contributing

Suggestions are welcome, especially pointers to studies we missed or corrections to the reported numbers. Please open an issue or a pull request with the paper link and the relevant table.

## License

The text, figures and tables in this repository are released under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). Each listed paper and dataset remains under the terms set by its own authors.
