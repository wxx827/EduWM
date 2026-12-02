# EduWM: Educational World Models [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

**EduWM: Educational World Models for Prediction, Simulation, and Decision-Making**

EduWM：教育世界模型——预测、模拟与决策

A curated list of **papers on world models for intelligent education**, covering learning-process prediction, instructional simulation, and instructional decision-making. This list accompanies the technical report *EduWM: Educational World Models for Prediction, Simulation, and Decision-Making*.

[Paper (PDF)](paper/World_Models_for_Intelligent_Education.pdf) · arXiv (link to be added) · [Hugging Face dataset](https://huggingface.co/datasets/wangjiaxing/EduWM) · [EduWM-Bench](benchmark/EduWM-Bench.md) · [References](REFERENCES.md)

#### Contributions are welcome! Please open an [issue](https://github.com/wxx827/EduWM/issues) or a [pull request](https://github.com/wxx827/EduWM/pulls) to add a paper or correct an entry.

If you find this repository useful, please consider [citing](#citation) and giving this list a star ⭐.

---

## Overview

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

---

World models learn internal representations of an environment and its dynamics, so that a system can predict what will happen, simulate interaction, and choose actions. Educational settings share these ingredients: a learner's knowledge changes over time and is only partly observable, instructional actions such as hints, explanations, and spaced practice change it, and classrooms involve several interacting participants. Knowledge tracing, POMDP-based tutoring, LLM-based student simulators, and multi-agent classrooms each address part of this problem, but they model different objects and are evaluated in different ways.

This survey organizes the work around three modeling targets (learners, learning tasks, and classroom interaction) and three uses (prediction, simulation, and decision-making). It reviews representative methods for learner dynamics modeling, educational simulators, and model-based instructional planning, compares 17 educational data resources, and proposes **EduWM-Bench**, an evaluation framework with four separately reported tasks: response prediction (R), action-conditioned prediction (A), multi-step dynamic simulation (T), and decision value (D).

<p align="center"><img src="figures/fig1_timeline.jpg" width="100%" alt="Development of world models and their applications in education"></p>

<p align="center"><img src="figures/fig_framework.jpg" width="100%" alt="Unified analytical framework"></p>

Figure 2 of the paper places representative studies in this framework; the numbers in brackets refer to the [reference list](REFERENCES.md).

<p align="center"><img src="figures/fig2_representative_studies.png" width="100%" alt="Representative studies"></p>

## Repository Layout

```text
paper/        PDF of the technical report
figures/      figures of the paper
benchmark/    EduWM-Bench task definitions, metrics and reporting requirements
data/         machine-readable versions of the tables (CSV) and references.bib
REFERENCES.md numbered reference list of the paper (126 works)
```

Entries follow the comparison tables of the paper. Years and descriptions are as reported in the original papers; studies use different data splits and evaluation settings, so values across entries are not directly comparable.

## World Model Foundations

* **World Models**. David Ha, Jürgen Schmidhuber. **`arXiv 2018`**. [[Paper](https://arxiv.org/abs/1803.10122)]
* **Learning Latent Dynamics for Planning from Pixels**. Danijar Hafner et al. **`ICML 2019`**. [[Paper](https://proceedings.mlr.press/v97/hafner19a.html)]
* **Dream to Control: Learning Behaviors by Latent Imagination**. Danijar Hafner et al. **`ICLR 2020`**. [[Paper](https://openreview.net/forum?id=S1lOTC4tDS)]
* **Mastering Atari, Go, chess and shogi by planning with a learned model**. Julian Schrittwieser et al. **`Nature 2020`**. [[Paper](https://doi.org/10.1038/s41586-020-03051-4)]
* **Mastering diverse control tasks through world models**. Danijar Hafner et al. **`Nature 2025`**. [[Paper](https://doi.org/10.1038/s41586-025-08744-2)]
* **Genie: Generative Interactive Environments**. Jake Bruce et al. **`ICML 2024`**. [[Paper](https://proceedings.mlr.press/v235/bruce24a.html)]
* **V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning**. Mahmoud Assran et al. **`arXiv 2025`**. [[Paper](https://arxiv.org/abs/2506.09985)]
* **Understanding World or Predicting Future? A Comprehensive Survey of World Models**. Jingtao Ding et al. **`ACM Computing Surveys 2025`**. [[Paper](https://doi.org/10.1145/3746449)]
* **World model for robot learning: A comprehensive survey**. Bohan Hou et al. **`The International Journal of Robotics Research 2026`**. [[Paper](https://doi.org/10.1177/02783649261488980)]

## Learning Process Prediction

### Learner State and Behavior Prediction

#### Probabilistic models and cognitive diagnosis

* **`BKT`**, Skill mastery probabilities and learning changes. **`UMUAI 1994`**. [[Paper](https://doi.org/10.1007/BF01099821)]
* **`G-DINA`**, Combinations of cognitive attributes and response performance. **`Psychometrika 2011`**. [[Paper](https://doi.org/10.1007/s11336-011-9207-7)]
* **`NeuralCD`**, Knowledge-concept mastery and response relationships. **`AAAI 2020`**. [[Paper](https://doi.org/10.1609/aaai.v34i04.6080)]

#### Sequence modeling methods

* **`DKT`**, Changes in knowledge states within response histories. **`NeurIPS 2015`**. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2015/file/bac9162b47c56fc8a4d2a519803d51b3-Paper.pdf)]
* **`DKVMN`**, Knowledge concepts and changes in their mastery. **`WWW 2017`**. [[Paper](https://doi.org/10.1145/3038912.3052580)]
* **`SAKT`**, Historical interactions relevant to the target item. **`EDM 2019`**. [[Paper](https://files.eric.ed.gov/fulltext/ED599186.pdf)]
* **`AKT`**, Item differences and decay of historical influence. **`KDD 2020`**. [[Paper](https://doi.org/10.1145/3394486.3403282)]
* **`simpleKT`**, Item differences and relationships within response sequences. **`ICLR 2023`**. [[Paper](https://openreview.net/forum?id=9HiGqC9C-KA)]
* **`DTransformer`**, stability of state diagnosis. **`WWW 2023`**. [[Paper](https://doi.org/10.1145/3543507.3583255)]

#### Learning fluctuations and uncertainty

* **`FlucKT`**, Long-term learning trends and short-term fluctuations. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i13.33562)]
* **`UKT`**, Knowledge states and uncertainty in interactions. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i27.35007)]

#### Knowledge relationship modeling

* **`DIKT`**, State changes at the item and knowledge-concept levels. **`Expert Systems with Applications 2026`**. [[Paper](https://doi.org/10.1016/j.eswa.2025.129658)]
* **`KT-DUSL`**, Propagation of mastery and uncertainty between knowledge concepts. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21040060)]

#### Response behavior modeling

* **`DACE`**, Knowledge states affected by guessing and copying. **`ACM TOIS 2025`**. [[Paper](https://doi.org/10.1145/3736576)]
* **`DFIKT`**, Response records, time, attempts, and hint information. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2026.115715)]

#### Language-model-assisted prediction

* **`OKT`**, Open-ended program responses and errors. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.254)]
* **`CIKT`**, Learner profiles and subsequent response performance. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.975)]
* **`IKT-EIA`**, Semantic explanations of knowledge states and subsequent responses. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2026.116071)]
* **`StatusKT`**, Ability performance in mathematical problem-solving. **`Findings of ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.findings-acl.961)]
* **`MicroC-KT`**, Individual histories and group response characteristics. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1182)]

> *Note.* Methods are grouped by their primary modeling focus; categories are not mutually exclusive. Knowledge mastery is estimated by the models. Generated responses or explanations do not, by themselves, establish instructional effectiveness.

### Learning Dynamics Conditioned on Instructional Actions

#### Instructional interventions

* **`Intervention-BKT`**, Knowledge mastery; response performance. **`ITS 2016`**. [[Paper](https://doi.org/10.1007/978-3-319-39583-8_20)]
* **`CtrKT`**, Knowledge states; test performance. **`Computers and Education: Artificial Intelligence 2024`**. [[Paper](https://doi.org/10.1016/j.caeai.2024.100292)]
* **Instructional POMDP**, Post-action instructional outcomes. **`Cognitive Science 2016`**. [[Paper](https://doi.org/10.1111/cogs.12290)]

#### Time intervals and forgetting

* **Half-Life Regression**, Delayed recall; memory retention. **`ACL 2016`**. [[Paper](https://doi.org/10.18653/v1/P16-1174)]
* **`LPKT`**, Knowledge updates and subsequent responses. **`KDD 2021`**. [[Paper](https://doi.org/10.1145/3447548.3467237)]
* **`LefoKT`**, adaptation to long histories; Subsequent responses. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i27.34998)]
* **`KVFKT`**, Responses; state updates. **`COLING 2025`**. [[Paper](https://aclanthology.org/2025.coling-main.297/)]
* **Tawatsuji and Yamamoto**, Knowledge states; responses. **`Behaviormetrika 2026`**. [[Paper](https://doi.org/10.1007/s41237-026-00300-0)]
* **Sha et al.**, Responses; forgetting. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2025.114884)]

#### Cross-period prediction and instructional effects

* **Schuetze et al.**, Future learning performance. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00508-3)]
* **Vanacore et al.**, On-demand tutoring in observational data; Intervention effects. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21039738)]
* **Ruan et al.**, Learning gains; individual differences. **`Machine Learning 2024`**. [[Paper](https://doi.org/10.1007/s10994-023-06423-9)]

> *Note.* CtrKT uses psychological experiment/course data; Half-Life Regression uses language-learning records; KVFKT uses multiple KT datasets. POMDPs rely on assumptions about states and transitions. Long histories, continuous state estimation, temporal extrapolation, and open-loop prediction should be distinguished; time intervals are not equivalent to instructional interventions.

### State and Outcome Prediction in Multimodal Learning Tasks

#### Geometry understanding, solving, and tool execution

* **`UniGeo`**, Calculation/proof correctness. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.218)]
* **`Geoint-R1`**, Reasoning and construction outcomes. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_Geoint-R1_Formalizing_Multimodal_Geometric_Reasoning_with_Dynamic_Auxiliary_Constructions_CVPR_2026_paper.html)]
* **`GGBench`**, Geometry generation and reasoning. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html)]
* **Mouselinos et al.**, Spatial relationships; construction solving. **`Findings of EMNLP 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.findings-emnlp.360)]
* **`GeoBuildBench`**, coverage; constraints. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.13167)]
* **Li et al.**, Teacher assessments: precision and pedagogical suitability. **`ICTMT 2026`**. [[Paper](https://ictmt17.org.uk/access-to-smp/)]

#### Science, programming, and instructional interaction

* **`ScienceWorld`**, rule execution and state updates; Task completion. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.775)]
* **`DiscoveryWorld`**, process; knowledge discovery. **`NeurIPS 2024`**. [[Paper](https://doi.org/10.52202/079017-0324)]
* **`InterCode`**, Interactive programming completion. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1035)]
* **`TutorGym`**, Agent behavior; instructional steps. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)]

#### Learning processes and diagnosis

* **`ProgFeed`**, Completion performance; feedback effects. **`Proceedings of the Impactful and Responsible AI Systems for Education Workshop 2026`**. [[Paper](https://proceedings.mlr.press/v339/heickal26a.html)]
* **Yasir et al.**, Diagnostic accuracy; feedback quality. **`BEA Workshop 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.bea-1.56)]

## Instructional Process Simulation

### Learner Simulation Models

#### Cognitive rules and skill learning

* **`SimStudent`**, Solution accuracy; tutor authoring. **`IJAIED 2015`**. [[Paper](https://doi.org/10.1007/s40593-014-0020-1)]
* **AL simulated learner**, Real versus simulated learning outcomes. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00511-8)]

#### Profiles and learning histories

* **Liu et al.**, scaffolding strategies of teachers. **`EMNLP 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.emnlp-main.37)]
* **`TeachTune`**, Teacher assessments; profile consistency. **`CHI 2025`**. [[Paper](https://doi.org/10.1145/3706598.3714054)]
* **Classroom Simulacra**, correctness and inter-student correlation. **`CHI 2025`**. [[Paper](https://doi.org/10.1145/3706598.3713773)]
* **Who Am I?**, comparison with real responses. **`EMNLP 2026`**. [[Paper](https://doi.org/10.18653/2026.emnlp-main.415)]

#### Cognitive differences and responsiveness to guidance

* **Wu et al.**, Cognitive and behavioral comparison of programs. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.488)]
* **Que et al.**, Same-item diagnosis; bias by ability level. **`Findings of ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.findings-acl.302)]
* **`CPT-Agent`**, Automatic and human evaluation; revisions. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.846)]
* **`StudentSim`**, Individual records; post-guidance responses. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)]
* **`HACHIMI-II`**, ability distributions and error reproduction. **`arXiv 2026 preprint`**. [[Paper](https://arxiv.org/abs/2610.19654)]

#### Simulation quality evaluation

* **Nguyen and Cao**, Grade appropriateness; knowledge scope. **`Journal of Science Education and Technology 2026`**. [[Paper](https://doi.org/10.1007/s10956-026-10333-5)]
* **Scarlatos et al.**, linguistic, behavioral, and cognitive dimensions. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)]

### Instructional Interaction and Classroom Simulation

#### Instructional interaction and collaborative learning

* **`SimClass`**, User experiments in two courses; interaction analysis. **`NAACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.naacl-long.520)]
* **`MAIC`**, Course pilots; learning behavior. **`Journal of Computer Science and Technology 2026`**. [[Paper](https://doi.org/10.1007/s11390-025-6000-0)]
* **`SAGE`**, Simulation evaluation; real-student study. **`AAAI 2026`**. [[Paper](https://doi.org/10.1609/aaai.v40i48.42120)]
* **Be My Mate**, System demonstration; preliminary functions. **`INLG (Demo) 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.inlg-demos.1)]
* **`PEERS`**, appropriateness of dialogue (preliminary). **`ACL (SRW) 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-srw.66)]
* **`AgentSchool`**, Simulated cognitive trajectories and group interaction. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.30144)]
* **Hao et al.**, Behavior and performance in actual courses. **`Computers & Education 2026`**. [[Paper](https://doi.org/10.1016/j.compedu.2025.105472)]

#### Teacher training and instructional evaluation

* **`SENEM-AI`**, Preliminary usability and experience. **`SoftwareX 2025`**. [[Paper](https://doi.org/10.1016/j.softx.2025.102278)]
* **`AI-ClassSims`**, no controlled effectiveness trial. **`IETC 2026`**. [[Paper](https://doi.org/10.1109/ietc69527.2026.11568604)]
* **`MAMS`**, 64 preservice teachers; behavioral analysis. **`Journal of Educational Computing Research 2026`**. [[Paper](https://doi.org/10.1177/07356331261494349)]
* **Dai et al.**, 22 preservice teachers; mixed methods. **`Learning and Instruction 2026`**. [[Paper](https://doi.org/10.1016/j.learninstruc.2026.102381)]
* **`EducationQ`**, expert and automatic assessment. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1576)]

### Using Simulators for Training and Evaluation

#### Instructional model training and agent testing

* **Dinucu-Jianu et al.**, Pedagogical quality; student problem solving. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.15)]
* **`StudentSim`**, responsiveness to guidance; chess expert assessment. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)]
* **Kadam et al.**, stability; cost. **`Simulation Modelling Practice and Theory 2026`**. [[Paper](https://doi.org/10.1016/j.simpat.2026.103316)]
* **`TutorGym`**, hint quality; learning curves. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)]
* **TRAVER / DICT**, Task completion; guidance success rate. **`Findings of ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.findings-acl.642)]

#### Instructional evaluation and simulation quality

* **`MathTutorBench`**, response; multi-turn performance. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.11)]
* **`EducationQ`**, feedback; strategy quality. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1576)]
* **Scarlatos et al.**, Linguistic, behavioral, and cognitive consistency. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)]
* **`StudentSimEval`**, responsiveness to guidance. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)]
* **Ion and Collins-Thompson**, Linguistic, cognitive, and joint distributions. **`L@S 2026`**. [[Paper](https://doi.org/10.1145/3774398.3811608)]
* **Li et al.**, epistemic network analysis. **`ICCE 2025`**. [[Paper](https://doi.org/10.58459/icce.2025.6066)]

> *Note.* Environments in the upper group are used to train or test instructional agents; those in the lower group evaluate instructional quality or the simulators themselves. StudentSim and StudentSimEval come from the same study and correspond to its training use and its evaluation protocol, respectively. MathTutorBench and EducationQ evaluate tutors rather than student simulators.

## Instructional Decision-Making

### Model-Based Instructional Planning

#### Learning dynamics and instructional arrangements

* **Rafferty et al.**, instructional efficiency. **`Cognitive Science 2016`**. [[Paper](https://doi.org/10.1111/cogs.12290)]
* **`Intervention-BKT`**, Post-intervention performance; not a complete planner. **`ITS 2016`**. [[Paper](https://doi.org/10.1007/978-3-319-39583-8_20)]
* **`CtrKT`**, Resources and instructional arrangements. **`Computers and Education: Artificial Intelligence 2024`**. [[Paper](https://doi.org/10.1016/j.caeai.2024.100292)]
* **Half-Life Regression**, Review arrangements; not optimal scheduling. **`ACL 2016`**. [[Paper](https://doi.org/10.18653/v1/P16-1174)]

#### Knowledge structure, pathways, and content generation

* **Vu et al.**, Prerequisites; topic sequencing. **`BEA Workshop 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.bea-1.53)]
* **`EduPlanner`**, Personalized instructional content. **`IEEE TLT 2025`**. [[Paper](https://doi.org/10.1109/tlt.2025.3561332)]
* **`Pxplore`**, policy optimization; Learning path selection. **`WWW 2026`**. [[Paper](https://doi.org/10.1145/3774904.3792245)]
* **`LearnerCoMPASS`**, Personalized knowledge paths. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.408)]
* **Goslen et al.**, Predicting subsequent task plans. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-024-00421-1)]
* **`PathBuilder`**, Content arrangements driven by diagnosis. **`ACL (Demo) 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-demo.50)]
* **`PersonaPath`**, Path validity and individual adaptation. **`IJCNLP-AACL 2026`**. [[Paper](https://doi.org/10.18653/2026.aacl-long.154)]

### World Models and Instructional Policy Learning

#### Historical data and real instruction

* **Zhou et al.**, Real classroom learning performance. **`IJAIED 2022`**. [[Paper](https://doi.org/10.1007/s40593-021-00269-9)]
* **Ruan et al.**, Post-test minus pre-test; NLG. **`Machine Learning 2024`**. [[Paper](https://doi.org/10.1007/s10994-023-06423-9)]
* **Alam et al.**, LE; tutor time. **`EDM 2024`**. [[Paper](https://doi.org/10.5281/zenodo.12729806)]
* **`DCQN`**, offline policy evaluation. **`Knowledge-Based Systems 2024`**. [[Paper](https://doi.org/10.1016/j.knosys.2023.111242)]
* **Gao et al.**, policy value estimation errors. **`AAAI 2024`**. [[Paper](https://doi.org/10.1609/aaai.v38i11.29102)]

#### Simulation training and policy evaluation

* **Kadam et al.**, time to mastery; cost. **`Simulation Modelling Practice and Theory 2026`**. [[Paper](https://doi.org/10.1016/j.simpat.2026.103316)]
* **`StudentSim`**, Accurate and personalized guidance; Expert human assessment. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)]
* **Che et al.**, Mean/median reward; feature ablation. **`Scientific Reports 2026`**. [[Paper](https://doi.org/10.1038/s41598-025-29892-5)]

#### Tutoring dialogue and reward design

* **Dinucu-Jianu et al.**, Δsolve rate; leaked solutions. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.15)]
* **`PEARL`**, teacher preference; rounds. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.29582)]
* **`Eduardo`**, pedagogical/factual metrics. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2610.06446)]

### Continuous Instruction and Feedback-Driven Decisions

#### Feedback and policy methods

* **BKT; instructional POMDP**, Feedback updates beliefs and subsequent actions. **`UMUAI; Cognitive Science 1994; 2016`**. [[Paper](https://doi.org/10.1007/BF01099821)] [[Paper](https://doi.org/10.1111/cogs.12290)]
* **Gao et al.**, Subgroup selection outperformed uniform selection (as reported). **`AAAI 2024`**. [[Paper](https://doi.org/10.1609/aaai.v38i11.29102)]
* **Che et al.**, without cognitive features 5.213; repeated rules 6.564. **`Scientific Reports 2026`**. [[Paper](https://doi.org/10.1038/s41598-025-29892-5)]

#### Real instructional experiments

* **Matayoshi et al.**, difference diminished over time. **`JEDM 2025`**. [[Paper](https://doi.org/10.5281/zenodo.15698758)]
* **Tithi et al.**, DRL 72.5; control 65.7. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2602.07308)]
* **Suen and Hung**, Cohen's d=0.39–0.90; no randomized control. **`IEEE TLT 2026`**. [[Paper](https://doi.org/10.1109/tlt.2026.3693864)]
* **Vanzo et al.**, Higher satisfaction and intention to continue; gains varied by class. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1502)]
* **Sibley et al.**, No significant group differences in learning, load, or experience. **`Computers and Education Open 2026`**. [[Paper](https://doi.org/10.1016/j.caeo.2026.100420)]
* **Tutor CoPilot**, SE=1.5 percentage points. **`arXiv 2026 revised preprint`**. [[Paper](https://arxiv.org/abs/2410.03017v3)]
* **Kestin et al.**, valid observations 142 vs. 174. **`Scientific Reports 2025`**. [[Paper](https://doi.org/10.1038/s41598-025-97652-6)]
* **Bastani et al.**, GPT Tutor not significantly different. **`PNAS 2025`**. [[Paper](https://doi.org/10.1073/pnas.2422633122)]

#### Participatory design, longitudinal and causal research

* **Ko and Hughes**, not an effectiveness trial. **`Computers and Education: Artificial Intelligence 2026`**. [[Paper](https://doi.org/10.1016/j.caeai.2026.100560)]
* **Schuetze et al.**, Temporal extrapolation failed to reproduce spacing effects. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00508-3)]
* **Vanacore et al.**, next skill about +3 percentage points. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21039738)]

> *Note.* The additional experiments have different controls and their effect magnitudes should not be compared across studies. Tutor CoPilot's sample and session counts follow the v3 full text; SE denotes standard error. Kestin et al. report post-test medians, and observation counts are not numbers of distinct students. Bastani et al.'s 17% is a relative decrease, not percentage points. Che et al. report simulated rewards, and PPO did not outperform repeated rules. Tithi et al. is a preprint; means follow Table 2, whereas group counts differ between Tables 1 and 2 (total N=113 in both). BARS denotes a behaviorally anchored rating scale. An uncontrolled pre/post-test cannot establish causality on its own. Vanacore et al. report model-adjusted session effects, contingent on identification assumptions, in percentage points.

## Data and Evaluation

### Educational Data Resources

#### Learning behavior and knowledge tracing data

* **`ASSISTments`**, Knowledge state and response prediction. **`Web resource 2009–2010`**. [[Paper](https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010)]
* **`EdNet`**, Learning behavior and sequential prediction. **`AIED 2020`**. [[Paper](https://doi.org/10.1007/978-3-030-52240-7_13)]
* **`XES3G5M`**, Knowledge tracing enhanced by semantics. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1429)]
* **`OULAD`**, Course performance and behavior prediction. **`Scientific Data 2017`**. [[Paper](https://doi.org/10.1038/sdata.2017.171)]
* **`MOOCCubeX`**, Learning resource and behavior modeling. **`CIKM 2021`**. [[Paper](https://doi.org/10.1145/3459637.3482010)]
* **Duolingo SLAM**, Language learning and memory modeling. **`BEA Workshop 2018`**. [[Paper](https://doi.org/10.18653/v1/W18-0506)]

#### Instructional dialogue and learning feedback data

* **`MathDial`**, Teaching behavior and response generation. **`Findings of EMNLP 2023`**. [[Paper](https://doi.org/10.18653/v1/2023.findings-emnlp.372)]
* **Eedi QATD-2k**, Student behavior and instructional interaction simulation. **`Hugging Face 2025`**. [[Paper](https://huggingface.co/datasets/Eedi/Question-Anchored-Tutoring-Dialogues-2k)]
* **`ProgFeed`**, Prediction of post-feedback behavior. **`Proceedings of the Impactful and Responsible AI Systems for Education Workshop 2026`**. [[Paper](https://proceedings.mlr.press/v339/heickal26a.html)]

#### Instructional experimental data

* **ASSISTments RCT**, Evaluation of intervention effects. **`L@S 2016`**. [[Paper](https://doi.org/10.1145/2876034.2893409)]
* **`CausalML`**, prediction conditioned on actions. **`arXiv 2022`**. [[Paper](https://arxiv.org/abs/2208.12610)]

#### Interactive tasks and execution environments

* **`ScienceWorld`**, Sequential task simulation. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.775)]
* **`DiscoveryWorld`**, Multi-step exploration and state prediction. **`NeurIPS 2024`**. [[Paper](https://doi.org/10.52202/079017-0324)]
* **`InterCode`**, Program operations and outcome prediction. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1035)]
* **`TutorGym`**, Interactive evaluation of teaching agents. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)]
* **`GGBench`**, Multimodal reasoning in geometry. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html)]
* **`GeoBuildBench`**, Executable geometric state verification. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.13167)]

> *Note.* Dataset scales are not directly comparable as data collection, public versions, and units of measurement differ. EdNet's size refers to KT4 action records. CausalML includes real and synthetic data of different kinds. MathDial student responses are simulated; outcomes in ScienceWorld and similar environments are not equivalent to actual learning gains.

Other data infrastructure discussed in the paper:

* **DataShop: A Data Repository and Analysis Service for the Learning Science Community (Interactive Event)**. John C. Stamper et al. **`AIED 2011`**. [[Paper](https://doi.org/10.1007/978-3-642-21869-9_129)]
* **Data and Competitions**. Eedi. **`Web resource, n.d.`**. [[Paper](https://www.eedi.com/data-and-competitions)]
* **E-TRIALS: Empowering Data-Driven Decisions to Enhance Computer-Based Learning Platforms**. Abubakir Siedahmed et al. **`arXiv 2025`**. [[Paper](https://arxiv.org/abs/2502.10545)]

### Evaluation of Educational and General World Models

* **pyKT: A Python Library to Benchmark Deep Learning based Knowledge Tracing Models**. Zitao Liu et al. **`NeurIPS 2022`**. [[Paper](https://doi.org/10.52202/068431-1347)]
* **Simulated Students in Tutoring Dialogues: Substance or Illusion?**. Alexander Scarlatos et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)]
* **WorldModelBench: Judging Video Generation Models As World Models**. Dacheng Li et al. **`NeurIPS 2025`**. [[Paper](https://doi.org/10.52202/085713-1834)]
* **Benchmarking World-Model Learning with Environment-Level Queries**. Archana Warrier et al. **`ICML 2026`**. [[Paper](https://proceedings.mlr.press/v306/warrier26a.html)]
* **CivWorldBench: Evaluating Language World Models in Structured Multi-Agent Sandbox Worlds**. Ang Li et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2610.16450)]
* **On Calibration of Modern Neural Networks**. Chuan Guo et al. **`ICML 2017`**. [[Paper](https://proceedings.mlr.press/v70/guo17a.html)]
* **Doubly Robust Off-policy Value Evaluation for Reinforcement Learning**. Nan Jiang, Lihong Li. **`ICML 2016`**. [[Paper](https://proceedings.mlr.press/v48/jiang16.html)]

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
  title       = {EduWM: Educational World Models for Prediction, Simulation, and Decision-Making},
  author      = {Wei, Jingxuan and Zhu, Junnan and Yu, Bihui and Wu, Xiaoming and Wang, Jiaxing and Dai, Xijun and Zou, Mingqi and Tian, Lixu and Tan, Song and Wang, Zhengyang and Liu, Yuwen and Sun, Linzhuang and He, Honghao and Tan, Cheng and Li, Siyuan and Xu, Yuhang and Dong, Jie and Liao, Yanghaoyu and Ji, Ruolin and Kong, Hanlin},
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
