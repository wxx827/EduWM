# EduWM: Educational World Models [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

**EduWM: Educational World Models for Prediction, Simulation, and Decision-Making**

EduWM：教育世界模型——预测、模拟与决策

A curated list of **papers on world models for intelligent education**, covering learning-process prediction, instructional simulation, and instructional decision-making. This list accompanies the technical report *EduWM: Educational World Models for Prediction, Simulation, and Decision-Making*.

[Paper (PDF)](paper/World_Models_for_Intelligent_Education.pdf) · arXiv (link to be added) · [Hugging Face dataset](https://huggingface.co/datasets/whh827/EduWM) · [EduWM-Bench](benchmark/EduWM-Bench.md) · [References](REFERENCES.md)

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
REFERENCES.md numbered reference list of the paper and contributed additions
CITATIONS.md  BibTeX record for each surveyed paper
```

Entries follow the comparison tables of the paper. Years and descriptions are as reported in the original papers; studies use different data splits and evaluation settings, so values across entries are not directly comparable.

## World Model Foundations

* **World Models**. David Ha, Jürgen Schmidhuber. **`arXiv 2018`**. [[Paper](https://arxiv.org/abs/1803.10122)] [[BibTeX](CITATIONS.md#cite-ha2018world)]
* **Learning Latent Dynamics for Planning from Pixels**. Danijar Hafner et al. **`ICML 2019`**. [[Paper](https://proceedings.mlr.press/v97/hafner19a.html)] [[BibTeX](CITATIONS.md#cite-hafner2019planet)]
* **Dream to Control: Learning Behaviors by Latent Imagination**. Danijar Hafner et al. **`ICLR 2020`**. [[Paper](https://openreview.net/forum?id=S1lOTC4tDS)] [[BibTeX](CITATIONS.md#cite-hafner2020dreamer)]
* **Mastering Atari, Go, chess and shogi by planning with a learned model**. Julian Schrittwieser et al. **`Nature 2020`**. [[Paper](https://doi.org/10.1038/s41586-020-03051-4)] [[BibTeX](CITATIONS.md#cite-schrittwieser2020muzero)]
* **Mastering diverse control tasks through world models**. Danijar Hafner et al. **`Nature 2025`**. [[Paper](https://doi.org/10.1038/s41586-025-08744-2)] [[BibTeX](CITATIONS.md#cite-hafner2025dreamerv3)]
* **Genie: Generative Interactive Environments**. Jake Bruce et al. **`ICML 2024`**. [[Paper](https://proceedings.mlr.press/v235/bruce24a.html)] [[BibTeX](CITATIONS.md#cite-bruce2024genie)]
* **V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning**. Mahmoud Assran et al. **`arXiv 2025`**. [[Paper](https://arxiv.org/abs/2506.09985)] [[BibTeX](CITATIONS.md#cite-assran2025vjepa2)]
* **Understanding World or Predicting Future? A Comprehensive Survey of World Models**. Jingtao Ding et al. **`ACM Computing Surveys 2025`**. [[Paper](https://doi.org/10.1145/3746449)] [[BibTeX](CITATIONS.md#cite-ding2025survey)]
* **World model for robot learning: A comprehensive survey**. Bohan Hou et al. **`The International Journal of Robotics Research 2026`**. [[Paper](https://doi.org/10.1177/02783649261488980)] [[BibTeX](CITATIONS.md#cite-hou2026robot)]

## Learning Process Prediction

### Learner State and Behavior Prediction

#### Probabilistic models and cognitive diagnosis

* **`BKT`**, Knowledge tracing: Modeling the acquisition of procedural knowledge. Albert T. Corbett and John R. Anderson. **`UMUAI 1994`**. [[Paper](https://doi.org/10.1007/BF01099821)] [[BibTeX](CITATIONS.md#cite-corbett1994knowledge)]
* **`G-DINA`**, The Generalized DINA Model Framework. Jimmy de la Torre. **`Psychometrika 2011`**. [[Paper](https://doi.org/10.1007/s11336-011-9207-7)] [[BibTeX](CITATIONS.md#cite-delatorre2011gdina)]
* **`NeuralCD`**, Neural Cognitive Diagnosis for Intelligent Education Systems. Fei Wang et al. **`AAAI 2020`**. [[Paper](https://doi.org/10.1609/aaai.v34i04.6080)] [[BibTeX](CITATIONS.md#cite-wang2020neuralcd)]

#### Sequence modeling methods

* **`DKT`**, Deep Knowledge Tracing. Chris Piech et al. **`NeurIPS 2015`**. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2015/file/bac9162b47c56fc8a4d2a519803d51b3-Paper.pdf)] [[BibTeX](CITATIONS.md#cite-piech2015dkt)]
* **`DKVMN`**, Dynamic Key-Value Memory Networks for Knowledge Tracing. Jiani Zhang et al. **`WWW 2017`**. [[Paper](https://doi.org/10.1145/3038912.3052580)] [[BibTeX](CITATIONS.md#cite-zhang2017dkvmn)]
* **`SAKT`**, A Self-Attentive Model for Knowledge Tracing. Shalini Pandey and George Karypis. **`EDM 2019`**. [[Paper](https://files.eric.ed.gov/fulltext/ED599186.pdf)] [[BibTeX](CITATIONS.md#cite-pandey2019sakt)]
* **`AKT`**, Context-Aware Attentive Knowledge Tracing. Aritra Ghosh et al. **`KDD 2020`**. [[Paper](https://doi.org/10.1145/3394486.3403282)] [[BibTeX](CITATIONS.md#cite-ghosh2020akt)]
* **`simpleKT`**, simpleKT: A Simple But Tough-to-Beat Baseline for Knowledge Tracing. Zitao Liu et al. **`ICLR 2023`**. [[Paper](https://openreview.net/forum?id=9HiGqC9C-KA)] [[BibTeX](CITATIONS.md#cite-liu2023simplekt)]
* **`DTransformer`**, Tracing Knowledge Instead of Patterns: Stable Knowledge Tracing with Diagnostic Transformer. Yu Yin et al. **`WWW 2023`**. [[Paper](https://doi.org/10.1145/3543507.3583255)] [[BibTeX](CITATIONS.md#cite-yin2023dtransformer)]

#### Learning fluctuations and uncertainty

* **`FlucKT`**, Cognitive Fluctuations Enhanced Attention Network for Knowledge Tracing. Mingliang Hou et al. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i13.33562)] [[BibTeX](CITATIONS.md#cite-hou2025fluckt)]
* **`UKT`**, Uncertainty-aware Knowledge Tracing. Weihua Cheng et al. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i27.35007)] [[BibTeX](CITATIONS.md#cite-cheng2025ukt)]

#### Knowledge relationship modeling

* **`DIKT`**, Interpretable knowledge tracing with dual-level knowledge states. Yanting Li et al. **`Expert Systems with Applications 2026`**. [[Paper](https://doi.org/10.1016/j.eswa.2025.129658)] [[BibTeX](CITATIONS.md#cite-li2026dikt)]
* **`KT-DUSL`**, A New Domain-Informed Learner Model with Uncertainty-Aware Knowledge Mastery Propagation. Rania Ait Chabane et al. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21040060)] [[BibTeX](CITATIONS.md#cite-aitchabane2026ktdusl)]

#### Response behavior modeling

* **`DACE`**, Debiased Cognition Representation Learning for Knowledge Tracing. Xiangwei Lv et al. **`ACM TOIS 2025`**. [[Paper](https://doi.org/10.1145/3736576)] [[BibTeX](CITATIONS.md#cite-lv2025dace)]
* **`DFIKT`**, Dual-domain knowledge fusion for interpretable knowledge tracing. Tao Zhou et al. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2026.115715)] [[BibTeX](CITATIONS.md#cite-zhou2026dfikt)]

#### Language-model-assisted prediction

* **`OKT`**, Open-ended Knowledge Tracing for Computer Science Education. Naiming Liu et al. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.254)] [[BibTeX](CITATIONS.md#cite-liu2022okt)]
* **`CIKT`**, CIKT: A Collaborative and Iterative Knowledge Tracing Framework with Large Language Models. Runze Li et al. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.975)] [[BibTeX](CITATIONS.md#cite-li2025cikt)]
* **`IKT-EIA`**, Interpretable knowledge tracing via explicit–implicit alignment. Ersheng Ni et al. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2026.116071)] [[BibTeX](CITATIONS.md#cite-ni2026ikteia)]
* **`StatusKT`**, Tracing Mathematical Proficiency Through Problem-Solving Processes. Jungyang Park et al. **`Findings of ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.findings-acl.961)] [[BibTeX](CITATIONS.md#cite-park2026statuskt)]
* **`MicroC-KT`**, MicroC-KT: Modeling Community Effect via Learning Micro-Environment for Evidence-Grounded Explainable Knowledge Tracing. Zhiyi Duan et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1182)] [[BibTeX](CITATIONS.md#cite-duan2026microckt)]

> *Note.* Methods are grouped by their primary modeling focus; categories are not mutually exclusive. Knowledge mastery is estimated by the models. Generated responses or explanations do not, by themselves, establish instructional effectiveness.

### Learning Dynamics Conditioned on Instructional Actions

#### Instructional interventions

* **`Intervention-BKT`**, Intervention-BKT: Incorporating Instructional Interventions into Bayesian Knowledge Tracing. Chen Lin and Min Chi. **`ITS 2016`**. [[Paper](https://doi.org/10.1007/978-3-319-39583-8_20)] [[BibTeX](CITATIONS.md#cite-lin2016intervention)]
* **`CtrKT`**, Control knowledge tracing: Modeling students' learning dynamics from a control-theory perspective. Cheng Ning Loong and Chih-Chen Chang. **`Computers and Education: Artificial Intelligence 2024`**. [[Paper](https://doi.org/10.1016/j.caeai.2024.100292)] [[BibTeX](CITATIONS.md#cite-loong2024ctrkt)]
* **Instructional POMDP**, Faster Teaching via POMDP Planning. Anna N. Rafferty et al. **`Cognitive Science 2016`**. [[Paper](https://doi.org/10.1111/cogs.12290)] [[BibTeX](CITATIONS.md#cite-rafferty2016pomdp)]

#### Time intervals and forgetting

* **Half-Life Regression**, A Trainable Spaced Repetition Model for Language Learning. Burr Settles and Brendan Meeder. **`ACL 2016`**. [[Paper](https://doi.org/10.18653/v1/P16-1174)] [[BibTeX](CITATIONS.md#cite-settles2016hlr)]
* **`LPKT`**, Learning Process-consistent Knowledge Tracing. Shuanghong Shen et al. **`KDD 2021`**. [[Paper](https://doi.org/10.1145/3447548.3467237)] [[BibTeX](CITATIONS.md#cite-shen2021lpkt)]
* **`LefoKT`**, Rethinking and Improving Student Learning and Forgetting Processes for Attention based Knowledge Tracing Models. Youheng Bai et al. **`AAAI 2025`**. [[Paper](https://doi.org/10.1609/aaai.v39i27.34998)] [[BibTeX](CITATIONS.md#cite-bai2025lefokt)]
* **`KVFKT`**, KVFKT: A New Horizon in Knowledge Tracing with Attention-Based Embedding and Forgetting Curve Integration. Quanlong Guan et al. **`COLING 2025`**. [[Paper](https://aclanthology.org/2025.coling-main.297/)] [[BibTeX](CITATIONS.md#cite-guan2025kvfkt)]
* **Tawatsuji and Yamamoto**, Dynamic computational tracking of learners' knowledge states based on the cognitive diagnostic model. Yoshimasa Tawatsuji and Sho Yamamoto. **`Behaviormetrika 2026`**. [[Paper](https://doi.org/10.1007/s41237-026-00300-0)] [[BibTeX](CITATIONS.md#cite-tawatsuji2026dynamic)]
* **Sha et al.**, Is there a better way to forget? Modelling memory decay in deep knowledge tracing. Alyssa Sha et al. **`Knowledge-Based Systems 2026`**. [[Paper](https://doi.org/10.1016/j.knosys.2025.114884)] [[BibTeX](CITATIONS.md#cite-sha2026forget)]

#### Cross-period prediction and instructional effects

* **Schuetze et al.**, Capturing Session-to-Session Dynamics of Learning and Forgetting: Testing the Limits of Knowledge Tracing Models. Brendan A. Schuetze et al. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00508-3)] [[BibTeX](CITATIONS.md#cite-schuetze2025session)]
* **Vanacore et al.**, A Causal Framework for Estimating Heterogeneous Effects of On-Demand Tutoring. Kirk Vanacore et al. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21039738)] [[BibTeX](CITATIONS.md#cite-vanacore2026causal)]
* **Ruan et al.**, Reinforcement learning tutor better supported lower performers in a math task. Sherry Ruan et al. **`Machine Learning 2024`**. [[Paper](https://doi.org/10.1007/s10994-023-06423-9)] [[BibTeX](CITATIONS.md#cite-ruan2024rltutor)]

> *Note.* CtrKT uses psychological experiment/course data; Half-Life Regression uses language-learning records; KVFKT uses multiple KT datasets. POMDPs rely on assumptions about states and transitions. Long histories, continuous state estimation, temporal extrapolation, and open-loop prediction should be distinguished; time intervals are not equivalent to instructional interventions.

### State and Outcome Prediction in Multimodal Learning Tasks

#### Geometry understanding, solving, and tool execution

* **`UniGeo`**, UniGeo: Unifying Geometry Logical Reasoning via Reformulating Mathematical Expression. Jiaqi Chen et al. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.218)] [[BibTeX](CITATIONS.md#cite-chen2022unigeo)]
* **`Geoint-R1`**, Geoint-R1: Formalizing Multimodal Geometric Reasoning with Dynamic Auxiliary Constructions. Jingxuan Wei et al. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_Geoint-R1_Formalizing_Multimodal_Geometric_Reasoning_with_Dynamic_Auxiliary_Constructions_CVPR_2026_paper.html)] [[BibTeX](CITATIONS.md#cite-wei2026geoint)]
* **`GGBench`**, GGBench: A Geometric Generative Reasoning Benchmark for Unified Multimodal Models. Jingxuan Wei et al. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html)] [[BibTeX](CITATIONS.md#cite-wei2026ggbench)]
* **Mouselinos et al.**, Beyond Lines and Circles: Unveiling the Geometric Reasoning Gap in Large Language Models. Spyridon Mouselinos et al. **`Findings of EMNLP 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.findings-emnlp.360)] [[BibTeX](CITATIONS.md#cite-mouselinos2024geometric)]
* **`GeoBuildBench`**, GeoBuildBench: A Benchmark for Interactive and Executable Geometry Construction from Natural Language. Jinwoong Kim et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.13167)] [[BibTeX](CITATIONS.md#cite-kim2026geobuildbench)]
* **Li et al.**, Construct or Command? Pedagogical Decision Making in GeoGebra Created versus AI-Generated Dynamic Applets. Donglin Li et al. **`ICTMT 2026`**. [[Paper](https://ictmt17.org.uk/access-to-smp/)] [[BibTeX](CITATIONS.md#cite-li2026construct)]

#### Science, programming, and instructional interaction

* **`ScienceWorld`**, ScienceWorld: Is your Agent Smarter than a 5th Grader?. Ruoyao Wang et al. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.775)] [[BibTeX](CITATIONS.md#cite-wang2022scienceworld)]
* **`DiscoveryWorld`**, DiscoveryWorld: A Virtual Environment for Developing and Evaluating Automated Scientific Discovery Agents. Peter Jansen et al. **`NeurIPS 2024`**. [[Paper](https://doi.org/10.52202/079017-0324)] [[BibTeX](CITATIONS.md#cite-jansen2024discoveryworld)]
* **`InterCode`**, InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback. John Yang et al. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1035)] [[BibTeX](CITATIONS.md#cite-yang2023intercode)]
* **`TutorGym`**, TutorGym: A Testbed for Evaluating AI Agents as Tutors and Students. Daniel Weitekamp et al. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)] [[BibTeX](CITATIONS.md#cite-weitekamp2025tutorgym)]

#### Learning processes and diagnosis

* **`ProgFeed`**, A Classroom Study of LLM-generated Feedback Intervention in Introductory Programming. Hasnain Heickal and Andrew Lan. **`Proceedings of the Impactful and Responsible AI Systems for Education Workshop 2026`**. [[Paper](https://proceedings.mlr.press/v339/heickal26a.html)] [[BibTeX](CITATIONS.md#cite-heickal2026progfeed)]
* **Yasir et al.**, Confirming Correct, Missing the Rest: LLM Tutoring Agents Struggle Where Feedback Matters Most. Tahreem Yasir et al. **`BEA Workshop 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.bea-1.56)] [[BibTeX](CITATIONS.md#cite-yasir2026confirming)]

## Instructional Process Simulation

### Learner Simulation Models

#### Cognitive rules and skill learning

* **`SimStudent`**, Teaching the Teacher: Tutoring SimStudent Leads to More Effective Cognitive Tutor Authoring. Noboru Matsuda et al. **`IJAIED 2015`**. [[Paper](https://doi.org/10.1007/s40593-014-0020-1)] [[BibTeX](CITATIONS.md#cite-matsuda2015simstudent)]
* **AL simulated learner**, Evidence and Theory for why the Best Example-Problem Ratio To Optimize Learning Gain Depends on Knowledge Content. Napol Rachatasumrit et al. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00511-8)] [[BibTeX](CITATIONS.md#cite-rachatasumrit2025evidence)]

#### Profiles and learning histories

* **Liu et al.**, Personality-aware Student Simulation for Conversational Intelligent Tutoring Systems. Zhengyuan Liu et al. **`EMNLP 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.emnlp-main.37)] [[BibTeX](CITATIONS.md#cite-liu2024personality)]
* **`TeachTune`**, TeachTune: Reviewing Pedagogical Agents Against Diverse Student Profiles with Simulated Students. Hyoungwook Jin et al. **`CHI 2025`**. [[Paper](https://doi.org/10.1145/3706598.3714054)] [[BibTeX](CITATIONS.md#cite-jin2025teachtune)]
* **Classroom Simulacra**, Classroom Simulacra: Building Contextual Student Generative Agents in Online Education for Learning Behavioral Simulation. Songlin Xu et al. **`CHI 2025`**. [[Paper](https://doi.org/10.1145/3706598.3713773)] [[BibTeX](CITATIONS.md#cite-xu2025simulacra)]
* **Who Am I?**, Who Am I? History-Aware Profiles for Student Simulation in Tutoring Dialogues. Zhangqi Duan et al. **`EMNLP 2026`**. [[Paper](https://doi.org/10.18653/2026.emnlp-main.415)] [[BibTeX](CITATIONS.md#cite-duan2026whoami)]

#### Cognitive differences and responsiveness to guidance

* **Wu et al.**, Embracing Imperfection: Simulating Students with Diverse Cognitive Levels Using LLM-based Agents. Tao Wu et al. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.488)] [[BibTeX](CITATIONS.md#cite-wu2025imperfection)]
* **Que et al.**, One LLM Does Not Simulate All Students: Ability-Aware Student Simulation via Cognitive Diagnosis Guided LLM Assignment. Huixing Que et al. **`Findings of ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.findings-acl.302)] [[BibTeX](CITATIONS.md#cite-que2026onellm)]
* **`CPT-Agent`**, CPT-Agent: A Cognitive Process Theory-driven Framework for Student Simulation in Writing Development. Yuhan Chen et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.846)] [[BibTeX](CITATIONS.md#cite-chen2026cptagent)]
* **`StudentSim`**, StudentSim: Training LLM-based Student Simulators. Ke Yang et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)] [[BibTeX](CITATIONS.md#cite-yang2026studentsim)]
* **`HACHIMI-II`**, HACHIMI-II: From Role-Play to Learner Behavior Modeling for Faithful Student Simulation. Yilin Jiang et al. **`arXiv 2026 preprint`**. [[Paper](https://arxiv.org/abs/2610.19654)] [[BibTeX](CITATIONS.md#cite-jiang2026hachimi)]

#### Simulation quality evaluation

* **Nguyen and Cao**, Exploring the Capacity of Large Language Models to Simulate Students' Scientific Thinking: Insights for Responsive Teaching. Ha Nguyen and Jie Cao. **`Journal of Science Education and Technology 2026`**. [[Paper](https://doi.org/10.1007/s10956-026-10333-5)] [[BibTeX](CITATIONS.md#cite-nguyen2026capacity)]
* **Scarlatos et al.**, Simulated Students in Tutoring Dialogues: Substance or Illusion?. Alexander Scarlatos et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)] [[BibTeX](CITATIONS.md#cite-scarlatos2026simulated)]

### Instructional Interaction and Classroom Simulation

#### Instructional interaction and collaborative learning

* **`SimClass`**, Simulating Classroom Education with LLM-Empowered Agents. Zheyuan Zhang et al. **`NAACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.naacl-long.520)] [[BibTeX](CITATIONS.md#cite-zhang2025simclass)]
* **`MAIC`**, From MOOC to MAIC: Reimagine Online Teaching and Learning Through LLM-Driven Agents. Ji-Fan Yu et al. **`Journal of Computer Science and Technology 2026`**. [[Paper](https://doi.org/10.1007/s11390-025-6000-0)] [[BibTeX](CITATIONS.md#cite-yu2026maic)]
* **`SAGE`**, SAGE: A Compositional Multi-Agent LLM Framework with Pedagogical Reasoning for Structured Collaborative Problem Solving. Van-Khanh Tran et al. **`AAAI 2026`**. [[Paper](https://doi.org/10.1609/aaai.v40i48.42120)] [[BibTeX](CITATIONS.md#cite-tran2026sage)]
* **Be My Mate**, Be My Mate: Simulating Virtual Students for collaboration using Large Language Models. Sergi Solera-Monforte et al. **`INLG (Demo) 2024`**. [[Paper](https://doi.org/10.18653/v1/2024.inlg-demos.1)] [[BibTeX](CITATIONS.md#cite-solera2024bemymate)]
* **`PEERS`**, Foundations of PEERS: Assessing LLM Role Performance in Educational Simulations. Jasper Meynard Arana et al. **`ACL (SRW) 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-srw.66)] [[BibTeX](CITATIONS.md#cite-arana2025peers)]
* **`AgentSchool`**, AgentSchool: An LLM-Powered Multi-Agent Simulation for Education. Yulei Ye et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.30144)] [[BibTeX](CITATIONS.md#cite-ye2026agentschool)]
* **`EduMirror`**, EduMirror: Modeling Educational Social Dynamics with Value-driven Multi-agent Simulation. Jingzhe Lin et al. **`ICML 2026`**. [[Paper](https://arxiv.org/abs/2606.07948)] [[BibTeX](CITATIONS.md#cite-lin2026edumirror)]
* **Hao et al.**, Mapping student-AI interaction dynamics in multi-agent learning environments: Supporting personalized learning and reducing performance gaps. Zhanxin Hao et al. **`Computers & Education 2026`**. [[Paper](https://doi.org/10.1016/j.compedu.2025.105472)] [[BibTeX](CITATIONS.md#cite-hao2026mapping)]

#### Teacher training and instructional evaluation

* **`SENEM-AI`**, SENEM-AI: Leveraging LLMs for student behavior simulation in virtual learning environments. Viviana Pentangelo et al. **`SoftwareX 2025`**. [[Paper](https://doi.org/10.1016/j.softx.2025.102278)] [[BibTeX](CITATIONS.md#cite-pentangelo2025senem)]
* **`AI-ClassSims`**, AI-ClassSims: Multi-Agent LLM Classroom Simulation with Real-Time Feedback for Teacher Training. Majid Memari and Krista Ruggles. **`IETC 2026`**. [[Paper](https://doi.org/10.1109/ietc69527.2026.11568604)] [[BibTeX](CITATIONS.md#cite-memari2026classsims)]
* **`MAMS`**, From Prompting to Scaffolding: Divergent Human–AI Interaction Pathways of Pre-Service Teachers in Multi-Agent Micro-Teaching Simulation (MAMS). Ruiqing Du et al. **`Journal of Educational Computing Research 2026`**. [[Paper](https://doi.org/10.1177/07356331261494349)] [[BibTeX](CITATIONS.md#cite-du2026mams)]
* **Dai et al.**, Investigating preservice teachers' emotions and dialogic teaching practices in simulation-based learning with artificial intelligence-powered virtual student agents. Chih-Pu Dai et al. **`Learning and Instruction 2026`**. [[Paper](https://doi.org/10.1016/j.learninstruc.2026.102381)] [[BibTeX](CITATIONS.md#cite-dai2026preservice)]
* **`EducationQ`**, EducationQ: Evaluating LLMs' Teaching Capabilities Through Multi-Agent Dialogue Framework. Yao Shi et al. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1576)] [[BibTeX](CITATIONS.md#cite-shi2025educationq)]

### Using Simulators for Training and Evaluation

#### Instructional model training and agent testing

* **Dinucu-Jianu et al.**, From Problem-Solving to Teaching Problem-Solving: Aligning LLMs with Pedagogy using Reinforcement Learning. David Dinucu-Jianu et al. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.15)] [[BibTeX](CITATIONS.md#cite-dinucu2025teaching)]
* **`StudentSim`**, StudentSim: Training LLM-based Student Simulators. Ke Yang et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)] [[BibTeX](CITATIONS.md#cite-yang2026studentsim)]
* **Kadam et al.**, A simulation framework for benchmarking reinforcement learning policies in adaptive mock-interview tutoring. Shilpa Kadam et al. **`Simulation Modelling Practice and Theory 2026`**. [[Paper](https://doi.org/10.1016/j.simpat.2026.103316)] [[BibTeX](CITATIONS.md#cite-kadam2026simulation)]
* **`TutorGym`**, TutorGym: A Testbed for Evaluating AI Agents as Tutors and Students. Daniel Weitekamp et al. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)] [[BibTeX](CITATIONS.md#cite-weitekamp2025tutorgym)]
* **TRAVER / DICT**, Training Turn-by-Turn Verifiers for Dialogue Tutoring Agents: The Curious Case of LLMs as Your Coding Tutors. Jian Wang et al. **`Findings of ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.findings-acl.642)] [[BibTeX](CITATIONS.md#cite-wang2025traver)]

#### Instructional evaluation and simulation quality

* **`MathTutorBench`**, MathTutorBench: A Benchmark for Measuring Open-ended Pedagogical Capabilities of LLM Tutors. Jakub Macina et al. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.11)] [[BibTeX](CITATIONS.md#cite-macina2025mathtutorbench)]
* **`EducationQ`**, EducationQ: Evaluating LLMs' Teaching Capabilities Through Multi-Agent Dialogue Framework. Yao Shi et al. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1576)] [[BibTeX](CITATIONS.md#cite-shi2025educationq)]
* **Scarlatos et al.**, Simulated Students in Tutoring Dialogues: Substance or Illusion?. Alexander Scarlatos et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)] [[BibTeX](CITATIONS.md#cite-scarlatos2026simulated)]
* **`StudentSimEval`**, StudentSim: Training LLM-based Student Simulators. Ke Yang et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)] [[BibTeX](CITATIONS.md#cite-yang2026studentsim)]
* **Ion and Collins-Thompson**, Measuring Simulation Fidelity via Statistical Detectability: A Diagnostic Framework for AI-Generated Tutoring Conversations. Michael Ion and Kevyn Collins-Thompson. **`L@S 2026`**. [[Paper](https://doi.org/10.1145/3774398.3811608)] [[BibTeX](CITATIONS.md#cite-ion2026fidelity)]
* **Li et al.**, How Real Is AI Tutoring? Comparing Simulated and Human Dialogues in One-on-One Instruction. Ruijia Li et al. **`ICCE 2025`**. [[Paper](https://doi.org/10.58459/icce.2025.6066)] [[BibTeX](CITATIONS.md#cite-li2025howreal)]

> *Note.* Environments in the upper group are used to train or test instructional agents; those in the lower group evaluate instructional quality or the simulators themselves. StudentSim and StudentSimEval come from the same study and correspond to its training use and its evaluation protocol, respectively. MathTutorBench and EducationQ evaluate tutors rather than student simulators.

## Instructional Decision-Making

### Model-Based Instructional Planning

#### Learning dynamics and instructional arrangements

* **Rafferty et al.**, Faster Teaching via POMDP Planning. Anna N. Rafferty et al. **`Cognitive Science 2016`**. [[Paper](https://doi.org/10.1111/cogs.12290)] [[BibTeX](CITATIONS.md#cite-rafferty2016pomdp)]
* **`Intervention-BKT`**, Intervention-BKT: Incorporating Instructional Interventions into Bayesian Knowledge Tracing. Chen Lin and Min Chi. **`ITS 2016`**. [[Paper](https://doi.org/10.1007/978-3-319-39583-8_20)] [[BibTeX](CITATIONS.md#cite-lin2016intervention)]
* **`CtrKT`**, Control knowledge tracing: Modeling students' learning dynamics from a control-theory perspective. Cheng Ning Loong and Chih-Chen Chang. **`Computers and Education: Artificial Intelligence 2024`**. [[Paper](https://doi.org/10.1016/j.caeai.2024.100292)] [[BibTeX](CITATIONS.md#cite-loong2024ctrkt)]
* **Half-Life Regression**, A Trainable Spaced Repetition Model for Language Learning. Burr Settles and Brendan Meeder. **`ACL 2016`**. [[Paper](https://doi.org/10.18653/v1/P16-1174)] [[BibTeX](CITATIONS.md#cite-settles2016hlr)]

#### Knowledge structure, pathways, and content generation

* **Vu et al.**, A Bayesian Approach to Inferring Prerequisite Structures and Topic Difficulty in Language Learning. Anh-Duc Vu et al. **`BEA Workshop 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.bea-1.53)] [[BibTeX](CITATIONS.md#cite-vu2025bayesian)]
* **`EduPlanner`**, EduPlanner: LLM-Based Multiagent Systems for Customized and Intelligent Instructional Design. Xueqiao Zhang et al. **`IEEE TLT 2025`**. [[Paper](https://doi.org/10.1109/tlt.2025.3561332)] [[BibTeX](CITATIONS.md#cite-zhang2025eduplanner)]
* **`Pxplore`**, Personalized Learning Path Planning through Goal-Driven Learner State Modeling. Joy Jia Yin Lim et al. **`WWW 2026`**. [[Paper](https://doi.org/10.1145/3774904.3792245)] [[BibTeX](CITATIONS.md#cite-lim2026pxplore)]
* **`LearnerCoMPASS`**, LearnerCoMPASS: Intelligent Tutoring System with Dynamic Cognitive Diagnosis and Multi-Model Path Planning. Ziji Sheng et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.408)] [[BibTeX](CITATIONS.md#cite-sheng2026learnercompass)]
* **Goslen et al.**, LLM-Based Student Plan Generation for Adaptive Scaffolding in Game-Based Learning Environments. Alex Goslen et al. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-024-00421-1)] [[BibTeX](CITATIONS.md#cite-goslen2025plan)]
* **`PathBuilder`**, PathBuilder: A Quality-Controlled LLM System for Personalized Learning Pathways. Jasper Meynard Arana et al. **`ACL (Demo) 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-demo.50)] [[BibTeX](CITATIONS.md#cite-arana2026pathbuilder)]
* **`PersonaPath`**, PersonaPath: Towards Knowledge-Centric Personalized Learning Path Planning. Yu Liu et al. **`IJCNLP-AACL 2026`**. [[Paper](https://doi.org/10.18653/2026.aacl-long.154)] [[BibTeX](CITATIONS.md#cite-liu2026personapath)]

### World Models and Instructional Policy Learning

#### Historical data and real instruction

* **Zhou et al.**, Leveraging Granularity: Hierarchical Reinforcement Learning for Pedagogical Policy Induction. Guojing Zhou et al. **`IJAIED 2022`**. [[Paper](https://doi.org/10.1007/s40593-021-00269-9)] [[BibTeX](CITATIONS.md#cite-zhou2022hierarchical)]
* **Ruan et al.**, Reinforcement learning tutor better supported lower performers in a math task. Sherry Ruan et al. **`Machine Learning 2024`**. [[Paper](https://doi.org/10.1007/s10994-023-06423-9)] [[BibTeX](CITATIONS.md#cite-ruan2024rltutor)]
* **Alam et al.**, How Much Training is Needed? Reducing Training Time using Deep Reinforcement Learning in an Intelligent Tutor. Nazia Alam et al. **`EDM 2024`**. [[Paper](https://doi.org/10.5281/zenodo.12729806)] [[BibTeX](CITATIONS.md#cite-alam2024training)]
* **`DCQN`**, Doubly constrained offline reinforcement learning for learning path recommendation. Yue Yun et al. **`Knowledge-Based Systems 2024`**. [[Paper](https://doi.org/10.1016/j.knosys.2023.111242)] [[BibTeX](CITATIONS.md#cite-yun2024dcqn)]
* **Gao et al.**, Get a Head Start: On-Demand Pedagogical Policy Selection in Intelligent Tutoring. Ge Gao et al. **`AAAI 2024`**. [[Paper](https://doi.org/10.1609/aaai.v38i11.29102)] [[BibTeX](CITATIONS.md#cite-gao2024headstart)]

#### Simulation training and policy evaluation

* **Kadam et al.**, A simulation framework for benchmarking reinforcement learning policies in adaptive mock-interview tutoring. Shilpa Kadam et al. **`Simulation Modelling Practice and Theory 2026`**. [[Paper](https://doi.org/10.1016/j.simpat.2026.103316)] [[BibTeX](CITATIONS.md#cite-kadam2026simulation)]
* **`StudentSim`**, StudentSim: Training LLM-based Student Simulators. Ke Yang et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2609.01591)] [[BibTeX](CITATIONS.md#cite-yang2026studentsim)]
* **Che et al.**, The necessity of multimodal feedback for learning effective pedagogical policies with reinforcement learning. Lingxuan Che et al. **`Scientific Reports 2026`**. [[Paper](https://doi.org/10.1038/s41598-025-29892-5)] [[BibTeX](CITATIONS.md#cite-che2026multimodal)]

#### Tutoring dialogue and reward design

* **Dinucu-Jianu et al.**, From Problem-Solving to Teaching Problem-Solving: Aligning LLMs with Pedagogy using Reinforcement Learning. David Dinucu-Jianu et al. **`EMNLP 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.emnlp-main.15)] [[BibTeX](CITATIONS.md#cite-dinucu2025teaching)]
* **`PEARL`**, PEARL: Training Socratic Tutors with Pedagogically Aligned Reinforcement Learning. Qikai Chang et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.29582)] [[BibTeX](CITATIONS.md#cite-chang2026pearl)]
* **`Eduardo`**, The Assistance Dilemma: Learning to Teach via Multi-Turn Reinforcement Learning. Jakub Macina et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2610.06446)] [[BibTeX](CITATIONS.md#cite-macina2026assistance)]

### Continuous Instruction and Feedback-Driven Decisions

#### Feedback and policy methods

* **BKT; instructional POMDP**, Knowledge tracing: Modeling the acquisition of procedural knowledge. Albert T. Corbett and John R. Anderson; Faster Teaching via POMDP Planning. Anna N. Rafferty et al. **`UMUAI; Cognitive Science 1994; 2016`**. [[Paper](https://doi.org/10.1007/BF01099821)] [[BibTeX](CITATIONS.md#cite-corbett1994knowledge)] [[Paper](https://doi.org/10.1111/cogs.12290)] [[BibTeX](CITATIONS.md#cite-rafferty2016pomdp)]
* **Gao et al.**, Get a Head Start: On-Demand Pedagogical Policy Selection in Intelligent Tutoring. Ge Gao et al. **`AAAI 2024`**. [[Paper](https://doi.org/10.1609/aaai.v38i11.29102)] [[BibTeX](CITATIONS.md#cite-gao2024headstart)]
* **Che et al.**, The necessity of multimodal feedback for learning effective pedagogical policies with reinforcement learning. Lingxuan Che et al. **`Scientific Reports 2026`**. [[Paper](https://doi.org/10.1038/s41598-025-29892-5)] [[BibTeX](CITATIONS.md#cite-che2026multimodal)]

#### Real instructional experiments

* **Matayoshi et al.**, Using a Randomized Experiment to Compare Mastery Learning Thresholds. Jeffrey Matayoshi et al. **`JEDM 2025`**. [[Paper](https://doi.org/10.5281/zenodo.15698758)] [[BibTeX](CITATIONS.md#cite-matayoshi2025mastery)]
* **Tithi et al.**, Adaptive Scaffolding for Cognitive Engagement in an Intelligent Tutoring System. Sutapa Dey Tithi et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2602.07308)] [[BibTeX](CITATIONS.md#cite-tithi2026adaptive)]
* **Suen and Hung**, An Interpretable Closed-Loop Intelligent Tutoring System for Multimodal Affective Feedback in Asynchronous Presentation Training. Hung-Yue Suen and Kuo-En Hung. **`IEEE TLT 2026`**. [[Paper](https://doi.org/10.1109/tlt.2026.3693864)] [[BibTeX](CITATIONS.md#cite-suen2026closedloop)]
* **Vanzo et al.**, GPT-4 as a Homework Tutor Can Improve Student Engagement and Learning Outcomes. Alessandro Vanzo et al. **`ACL 2025`**. [[Paper](https://doi.org/10.18653/v1/2025.acl-long.1502)] [[BibTeX](CITATIONS.md#cite-vanzo2025gpt4)]
* **Sibley et al.**, Effectiveness of adaptive versus non-adaptive intelligent tutoring systems in early primary mathematics. Leonie Sibley et al. **`Computers and Education Open 2026`**. [[Paper](https://doi.org/10.1016/j.caeo.2026.100420)] [[BibTeX](CITATIONS.md#cite-sibley2026adaptive)]
* **Tutor CoPilot**, Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise. Rose E. Wang et al. **`arXiv 2026 revised preprint`**. [[Paper](https://arxiv.org/abs/2410.03017v3)] [[BibTeX](CITATIONS.md#cite-wang2024tutorcopilot)]
* **Kestin et al.**, AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. Greg Kestin et al. **`Scientific Reports 2025`**. [[Paper](https://doi.org/10.1038/s41598-025-97652-6)] [[BibTeX](CITATIONS.md#cite-kestin2025aitutoring)]
* **Bastani et al.**, Generative AI without guardrails can harm learning: Evidence from high school mathematics. Hamsa Bastani et al. **`PNAS 2025`**. [[Paper](https://doi.org/10.1073/pnas.2422633122)] [[BibTeX](CITATIONS.md#cite-bastani2025guardrails)]

#### Participatory design, longitudinal and causal research

* **Ko and Hughes**, Value-sensitive design in action: Designing student-centered intelligent tutoring systems with community college students and instructors. Eunhye Grace Ko and Joan E. Hughes. **`Computers and Education: Artificial Intelligence 2026`**. [[Paper](https://doi.org/10.1016/j.caeai.2026.100560)] [[BibTeX](CITATIONS.md#cite-ko2026valuesensitive)]
* **Schuetze et al.**, Capturing Session-to-Session Dynamics of Learning and Forgetting: Testing the Limits of Knowledge Tracing Models. Brendan A. Schuetze et al. **`IJAIED 2025`**. [[Paper](https://doi.org/10.1007/s40593-025-00508-3)] [[BibTeX](CITATIONS.md#cite-schuetze2025session)]
* **Vanacore et al.**, A Causal Framework for Estimating Heterogeneous Effects of On-Demand Tutoring. Kirk Vanacore et al. **`EDM 2026`**. [[Paper](https://doi.org/10.5281/zenodo.21039738)] [[BibTeX](CITATIONS.md#cite-vanacore2026causal)]

> *Note.* The additional experiments have different controls and their effect magnitudes should not be compared across studies. Tutor CoPilot's sample and session counts follow the v3 full text; SE denotes standard error. Kestin et al. report post-test medians, and observation counts are not numbers of distinct students. Bastani et al.'s 17% is a relative decrease, not percentage points. Che et al. report simulated rewards, and PPO did not outperform repeated rules. Tithi et al. is a preprint; means follow Table 2, whereas group counts differ between Tables 1 and 2 (total N=113 in both). BARS denotes a behaviorally anchored rating scale. An uncontrolled pre/post-test cannot establish causality on its own. Vanacore et al. report model-adjusted session effects, contingent on identification assumptions, in percentage points.

## Data and Evaluation

### Educational Data Resources

#### Learning behavior and knowledge tracing data

* **`ASSISTments`**, Skill-builder Data 2009–2010. ASSISTments. **`Web resource 2009–2010`**. [[Paper](https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010)] [[BibTeX](CITATIONS.md#cite-assistments2010data)]
* **`EdNet`**, EdNet: A Large-Scale Hierarchical Dataset in Education. Youngduck Choi et al. **`AIED 2020`**. [[Paper](https://doi.org/10.1007/978-3-030-52240-7_13)] [[BibTeX](CITATIONS.md#cite-choi2020ednet)]
* **`XES3G5M`**, XES3G5M: A Knowledge Tracing Benchmark Dataset with Auxiliary Information. Zitao Liu et al. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1429)] [[BibTeX](CITATIONS.md#cite-liu2023xes3g5m)]
* **`OULAD`**, Open University Learning Analytics dataset. Jakub Kuzilek et al. **`Scientific Data 2017`**. [[Paper](https://doi.org/10.1038/sdata.2017.171)] [[BibTeX](CITATIONS.md#cite-kuzilek2017oulad)]
* **`MOOCCubeX`**, MOOCCubeX: A Large Knowledge-centered Repository for Adaptive Learning in MOOCs. Jifan Yu et al. **`CIKM 2021`**. [[Paper](https://doi.org/10.1145/3459637.3482010)] [[BibTeX](CITATIONS.md#cite-yu2021mooccubex)]
* **Duolingo SLAM**, Second Language Acquisition Modeling. Burr Settles et al. **`BEA Workshop 2018`**. [[Paper](https://doi.org/10.18653/v1/W18-0506)] [[BibTeX](CITATIONS.md#cite-settles2018slam)]

#### Instructional dialogue and learning feedback data

* **`MathDial`**, MathDial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems. Jakub Macina et al. **`Findings of EMNLP 2023`**. [[Paper](https://doi.org/10.18653/v1/2023.findings-emnlp.372)] [[BibTeX](CITATIONS.md#cite-macina2023mathdial)]
* **Eedi QATD-2k**, Question-Anchored-Tutoring-Dialogues-2k. Eedi. **`Hugging Face 2025`**. [[Paper](https://huggingface.co/datasets/Eedi/Question-Anchored-Tutoring-Dialogues-2k)] [[BibTeX](CITATIONS.md#cite-eedi2025qatd)]
* **`ProgFeed`**, A Classroom Study of LLM-generated Feedback Intervention in Introductory Programming. Hasnain Heickal and Andrew Lan. **`Proceedings of the Impactful and Responsible AI Systems for Education Workshop 2026`**. [[Paper](https://proceedings.mlr.press/v339/heickal26a.html)] [[BibTeX](CITATIONS.md#cite-heickal2026progfeed)]

#### Instructional experimental data

* **ASSISTments RCT**, ASSISTments Dataset from Multiple Randomized Controlled Experiments. Douglas Selent et al. **`L@S 2016`**. [[Paper](https://doi.org/10.1145/2876034.2893409)] [[BibTeX](CITATIONS.md#cite-selent2016assistments)]
* **`CausalML`**, NeurIPS Competition Instructions and Guide: Causal Insights for Learning Paths in Education. Wenbo Gong et al. **`arXiv 2022`**. [[Paper](https://arxiv.org/abs/2208.12610)] [[BibTeX](CITATIONS.md#cite-gong2022causal)]

#### Interactive tasks and execution environments

* **`ScienceWorld`**, ScienceWorld: Is your Agent Smarter than a 5th Grader?. Ruoyao Wang et al. **`EMNLP 2022`**. [[Paper](https://doi.org/10.18653/v1/2022.emnlp-main.775)] [[BibTeX](CITATIONS.md#cite-wang2022scienceworld)]
* **`DiscoveryWorld`**, DiscoveryWorld: A Virtual Environment for Developing and Evaluating Automated Scientific Discovery Agents. Peter Jansen et al. **`NeurIPS 2024`**. [[Paper](https://doi.org/10.52202/079017-0324)] [[BibTeX](CITATIONS.md#cite-jansen2024discoveryworld)]
* **`InterCode`**, InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback. John Yang et al. **`NeurIPS 2023`**. [[Paper](https://doi.org/10.52202/075280-1035)] [[BibTeX](CITATIONS.md#cite-yang2023intercode)]
* **`TutorGym`**, TutorGym: A Testbed for Evaluating AI Agents as Tutors and Students. Daniel Weitekamp et al. **`AIED 2025`**. [[Paper](https://doi.org/10.1007/978-3-031-98420-4_26)] [[BibTeX](CITATIONS.md#cite-weitekamp2025tutorgym)]
* **`GGBench`**, GGBench: A Geometric Generative Reasoning Benchmark for Unified Multimodal Models. Jingxuan Wei et al. **`CVPR 2026`**. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_GGBench_A_Geometric_Generative_Reasoning_Benchmark_for_Unified_Multimodal_Models_CVPR_2026_paper.html)] [[BibTeX](CITATIONS.md#cite-wei2026ggbench)]
* **`GeoBuildBench`**, GeoBuildBench: A Benchmark for Interactive and Executable Geometry Construction from Natural Language. Jinwoong Kim et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2605.13167)] [[BibTeX](CITATIONS.md#cite-kim2026geobuildbench)]

> *Note.* Dataset scales are not directly comparable as data collection, public versions, and units of measurement differ. EdNet's size refers to KT4 action records. CausalML includes real and synthetic data of different kinds. MathDial student responses are simulated; outcomes in ScienceWorld and similar environments are not equivalent to actual learning gains.

Other data infrastructure discussed in the paper:

* **DataShop: A Data Repository and Analysis Service for the Learning Science Community (Interactive Event)**. John C. Stamper et al. **`AIED 2011`**. [[Paper](https://doi.org/10.1007/978-3-642-21869-9_129)] [[BibTeX](CITATIONS.md#cite-stamper2011datashop)]
* **Data and Competitions**. Eedi. **`Web resource, n.d.`**. [[Paper](https://www.eedi.com/data-and-competitions)] [[BibTeX](CITATIONS.md#cite-eedi2026data)]
* **E-TRIALS: Empowering Data-Driven Decisions to Enhance Computer-Based Learning Platforms**. Abubakir Siedahmed et al. **`arXiv 2025`**. [[Paper](https://arxiv.org/abs/2502.10545)] [[BibTeX](CITATIONS.md#cite-siedahmed2025etrials)]

### Evaluation of Educational and General World Models

* **pyKT: A Python Library to Benchmark Deep Learning based Knowledge Tracing Models**. Zitao Liu et al. **`NeurIPS 2022`**. [[Paper](https://doi.org/10.52202/068431-1347)] [[BibTeX](CITATIONS.md#cite-liu2022pykt)]
* **Simulated Students in Tutoring Dialogues: Substance or Illusion?**. Alexander Scarlatos et al. **`ACL 2026`**. [[Paper](https://doi.org/10.18653/v1/2026.acl-long.1960)] [[BibTeX](CITATIONS.md#cite-scarlatos2026simulated)]
* **WorldModelBench: Judging Video Generation Models As World Models**. Dacheng Li et al. **`NeurIPS 2025`**. [[Paper](https://doi.org/10.52202/085713-1834)] [[BibTeX](CITATIONS.md#cite-li2025worldmodelbench)]
* **Benchmarking World-Model Learning with Environment-Level Queries**. Archana Warrier et al. **`ICML 2026`**. [[Paper](https://proceedings.mlr.press/v306/warrier26a.html)] [[BibTeX](CITATIONS.md#cite-warrier2026worldtest)]
* **CivWorldBench: Evaluating Language World Models in Structured Multi-Agent Sandbox Worlds**. Ang Li et al. **`arXiv 2026`**. [[Paper](https://arxiv.org/abs/2610.16450)] [[BibTeX](CITATIONS.md#cite-li2026civworldbench)]
* **On Calibration of Modern Neural Networks**. Chuan Guo et al. **`ICML 2017`**. [[Paper](https://proceedings.mlr.press/v70/guo17a.html)] [[BibTeX](CITATIONS.md#cite-guo2017calibration)]
* **Doubly Robust Off-policy Value Evaluation for Reinforcement Learning**. Nan Jiang, Lihong Li. **`ICML 2016`**. [[Paper](https://proceedings.mlr.press/v48/jiang16.html)] [[BibTeX](CITATIONS.md#cite-jiang2016doubly)]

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
  author      = {Wei, Jingxuan and Zhu, Junnan and Wang, Jiaxing and Yu, Bihui and Wu, Xiaoming and Dai, Xijun and Zou, Mingqi and Tian, Lixu and Tan, Song and Wang, Zhengyang and Liu, Yuwen and Sun, Linzhuang and He, Honghao and Tan, Cheng and Li, Siyuan and Xu, Yuhang and Dong, Jie and Liao, Yanghaoyu and Ji, Ruolin and Kong, Hanlin},
  institution = {Qilu University of Technology (Shandong Academy of Sciences) and National Supercomputing Center in Jinan and University of Chinese Academy of Sciences and Tencent},
  type        = {Technical Report},
  year        = {2026},
  month       = nov,
  url         = {https://github.com/wxx827/EduWM}
}
```

## Contributing

Suggestions are welcome, especially pointers to studies we missed or corrections to the reported numbers. Please open an issue or a pull request with the paper link and the relevant table.

## License

The text, figures and tables in this repository are released under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). Each listed paper and dataset remains under the terms set by its own authors.
