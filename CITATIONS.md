# BibTeX

One BibTeX record for each surveyed paper. The [[BibTeX]] link after [[Paper]] in [README.md](README.md) opens the record below.

<a id="cite-https://doi.org/10.5281/zenodo.1207631"></a>

## https://doi.org/10.5281/zenodo.1207631

```bibtex
@article{https://doi.org/10.5281/zenodo.1207631,
  doi = {10.5281/ZENODO.1207631},
  
  url = {https://zenodo.org/record/1207631},
  
  author = {Ha, David and Schmidhuber, Jürgen},
  
  title = {World Models},
  
  publisher = {Zenodo},
  
  year = {2018},
  
  copyright = {Creative Commons Attribution 4.0}
}
```

<a id="cite-pmlr-v97-hafner19a"></a>

## pmlr-v97-hafner19a

```bibtex
@InProceedings{pmlr-v97-hafner19a,
  title = 	 {Learning Latent Dynamics for Planning from Pixels},
  author =       {Hafner, Danijar and Lillicrap, Timothy and Fischer, Ian and Villegas, Ruben and Ha, David and Lee, Honglak and Davidson, James},
  booktitle = 	 {Proceedings of the 36th International Conference on Machine Learning},
  pages = 	 {2555--2565},
  year = 	 {2019},
  editor = 	 {Chaudhuri, Kamalika and Salakhutdinov, Ruslan},
  volume = 	 {97},
  series = 	 {Proceedings of Machine Learning Research},
  month = 	 {09--15 Jun},
  publisher =    {PMLR},
  pdf = 	 {http://proceedings.mlr.press/v97/hafner19a/hafner19a.pdf},
  url = 	 {https://proceedings.mlr.press/v97/hafner19a.html},
  abstract = 	 {Planning has been very successful for control tasks with known environment dynamics. To leverage planning in unknown environments, the agent needs to learn the dynamics from interactions with the world. However, learning dynamics models that are accurate enough for planning has been a long-standing challenge, especially in image-based domains. We propose the Deep Planning Network (PlaNet), a purely model-based agent that learns the environment dynamics from images and chooses actions through fast online planning in latent space. To achieve high performance, the dynamics model must accurately predict the rewards ahead for multiple time steps. We approach this using a latent dynamics model with both deterministic and stochastic transition components. Moreover, we propose a multi-step variational inference objective that we name latent overshooting. Using only pixel observations, our agent solves continuous control tasks with contact dynamics, partial observability, and sparse rewards, which exceed the difficulty of tasks that were previously solved by planning with learned models. PlaNet uses substantially fewer episodes and reaches final performance close to and sometimes higher than strong model-free algorithms.}
}
```

<a id="cite-Hafner2020Dream"></a>

## Hafner2020Dream

```bibtex
@inproceedings{
Hafner2020Dream,
title={Dream to Control: Learning Behaviors by Latent Imagination},
author={Danijar Hafner and Timothy Lillicrap and Jimmy Ba and Mohammad Norouzi},
booktitle={International Conference on Learning Representations},
year={2020},
url={https://openreview.net/forum?id=S1lOTC4tDS}
}
```

<a id="cite-Schrittwieser2020"></a>

## Schrittwieser2020

```bibtex
@Article{Schrittwieser2020,
author="Schrittwieser, Julian
and Antonoglou, Ioannis
and Hubert, Thomas
and Simonyan, Karen
and Sifre, Laurent
and Schmitt, Simon
and Guez, Arthur
and Lockhart, Edward
and Hassabis, Demis
and Graepel, Thore
and Lillicrap, Timothy
and Silver, David",
title="Mastering Atari, Go, chess and shogi by planning with a learned model",
journal="Nature",
year="2020",
month="Dec",
day="01",
volume="588",
number="7839",
pages="604--609",
abstract="Constructing agents with planning capabilities has long been one of the main challenges in the pursuit of artificial intelligence. Tree-based planning methods have enjoyed huge success in challenging domains, such as chess1 and Go2, where a perfect simulator is available. However, in real-world problems, the dynamics governing the environment are often complex and unknown. Here we present the MuZero algorithm, which, by combining a tree-based search with a learned model, achieves superhuman performance in a range of challenging and visually complex domains, without any knowledge of their underlying dynamics. The MuZero algorithm learns an iterable model that produces predictions relevant to planning: the action-selection policy, the value function and the reward. When evaluated on 57 different Atari games3---the canonical video game environment for testing artificial intelligence techniques, in which model-based planning approaches have historically struggled4---the MuZero algorithm achieved state-of-the-art performance. When evaluated on Go, chess and shogi---canonical environments for high-performance planning---the MuZero algorithm matched, without any knowledge of the game dynamics, the superhuman performance of the AlphaZero algorithm5 that was supplied with the rules of the game.",
issn="1476-4687",
doi="10.1038/s41586-020-03051-4",
url="https://doi.org/10.1038/s41586-020-03051-4"
}
```

<a id="cite-Hafner2025"></a>

## Hafner2025

```bibtex
@Article{Hafner2025,
author="Hafner, Danijar
and Pasukonis, Jurgis
and Ba, Jimmy
and Lillicrap, Timothy",
title="Mastering diverse control tasks through world models",
journal="Nature",
year="2025",
month="Apr",
day="01",
volume="640",
number="8059",
pages="647--653",
abstract="Developing a general algorithm that learns to solve tasks across a wide range of applications has been a fundamental challenge in artificial intelligence. Although current reinforcement-learning algorithms can be readily applied to tasks similar to what they have been developed for, configuring them for new application domains requires substantial human expertise and experimentation1,2. Here we present the third generation of Dreamer, a general algorithm that outperforms specialized methods across over 150 diverse tasks, with a single configuration. Dreamer learns a model of the environment and improves its behaviour by imagining future scenarios. Robustness techniques based on normalization, balancing and transformations enable stable learning across domains. Applied out of the box, Dreamer is, to our knowledge, the first algorithm to collect diamonds in Minecraft from scratch without human data or curricula. This achievement has been posed as a substantial challenge in artificial intelligence that requires exploring farsighted strategies from pixels and sparse rewards in an open world3. Our work allows solving challenging control problems without extensive experimentation, making reinforcement learning broadly applicable.",
issn="1476-4687",
doi="10.1038/s41586-025-08744-2",
url="https://doi.org/10.1038/s41586-025-08744-2"
}
```

<a id="cite-pmlr-v235-bruce24a"></a>

## pmlr-v235-bruce24a

```bibtex
@InProceedings{pmlr-v235-bruce24a,
  title = 	 {Genie: Generative Interactive Environments},
  author =       {Bruce, Jake and Dennis, Michael D and Edwards, Ashley and Parker-Holder, Jack and Shi, Yuge and Hughes, Edward and Lai, Matthew and Mavalankar, Aditi and Steigerwald, Richie and Apps, Chris and Aytar, Yusuf and Bechtle, Sarah Maria Elisabeth and Behbahani, Feryal and Chan, Stephanie C.Y. and Heess, Nicolas and Gonzalez, Lucy and Osindero, Simon and Ozair, Sherjil and Reed, Scott and Zhang, Jingwei and Zolna, Konrad and Clune, Jeff and Freitas, Nando De and Singh, Satinder and Rockt\"{a}schel, Tim},
  booktitle = 	 {Proceedings of the 41st International Conference on Machine Learning},
  pages = 	 {4603--4623},
  year = 	 {2024},
  editor = 	 {Salakhutdinov, Ruslan and Kolter, Zico and Heller, Katherine and Weller, Adrian and Oliver, Nuria and Scarlett, Jonathan and Berkenkamp, Felix},
  volume = 	 {235},
  series = 	 {Proceedings of Machine Learning Research},
  month = 	 {21--27 Jul},
  publisher =    {PMLR},
  pdf = 	 {https://raw.githubusercontent.com/mlresearch/v235/main/assets/bruce24a/bruce24a.pdf},
  url = 	 {https://proceedings.mlr.press/v235/bruce24a.html},
  abstract = 	 {We introduce Genie, the first <em>generative interactive environment</em> trained in an unsupervised manner from unlabelled Internet videos. The model can be prompted to generate an endless variety of action-controllable virtual worlds described through text, synthetic images, photographs, and even sketches. At 11B parameters, Genie can be considered a <em>foundation world model</em>. It is comprised of a spatiotemporal video tokenizer, an autoregressive dynamics model, and a simple and scalable latent action model. Genie enables users to act in the generated environments on a frame-by-frame basis <em>despite training without any ground-truth action labels</em> or other domain specific requirements typically found in the world model literature. Further the resulting learned latent action space facilitates training agents to imitate behaviors from unseen videos, opening the path for training generalist agents of the future.}
}
```

<a id="cite-assran2025vjepa2selfsupervisedvideo"></a>

## assran2025vjepa2selfsupervisedvideo

```bibtex
@misc{assran2025vjepa2selfsupervisedvideo,
      title={V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning}, 
      author={Mido Assran and Adrien Bardes and David Fan and Quentin Garrido and Russell Howes and Mojtaba and Komeili and Matthew Muckley and Ammar Rizvi and Claire Roberts and Koustuv Sinha and Artem Zholus and Sergio Arnaud and Abha Gejji and Ada Martin and Francois Robert Hogan and Daniel Dugas and Piotr Bojanowski and Vasil Khalidov and Patrick Labatut and Francisco Massa and Marc Szafraniec and Kapil Krishnakumar and Yong Li and Xiaodong Ma and Sarath Chandar and Franziska Meier and Yann LeCun and Michael Rabbat and Nicolas Ballas},
      year={2025},
      eprint={2506.09985},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2506.09985}, 
}
```

<a id="cite-10.1145/3746449"></a>

## 10.1145/3746449

```bibtex
@article{10.1145/3746449,
author = {Ding, Jingtao and Zhang, Yunke and Shang, Yu and Zhang, Yuheng and Zong, Zefang and Feng, Jie and Yuan, Yuan and Su, Hongyuan and Li, Nian and Sukiennik, Nicholas and Xu, Fengli and Li, Yong},
title = {Understanding World or Predicting Future? A Comprehensive Survey of World Models},
year = {2025},
issue_date = {February 2026},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {58},
number = {3},
issn = {0360-0300},
url = {https://doi.org/10.1145/3746449},
doi = {10.1145/3746449},
abstract = {The concept of world models has garnered significant attention due to advancements in multimodal large language models such as GPT-4 and video generation models such as Sora, which are central to the pursuit of artificial general intelligence. This survey offers a comprehensive review of the literature on world models. Generally, world models are regarded as tools for either understanding the present state of the world or predicting its future dynamics. This review presents a systematic categorization of world models, emphasizing two primary functions: (1) constructing internal representations to understand the mechanisms of the world, and (2) predicting future states to simulate and guide decision-making. Initially, we examine the current progress in these two categories. We then explore the application of world models in key domains, including autonomous driving, robotics, and social simulacra, with a focus on how each domain utilizes these aspects. Finally, we outline key challenges and provide insights into potential future research directions. We summarize the representative articles along with their code repositories in .},
journal = {ACM Comput. Surv.},
month = sep,
articleno = {57},
numpages = {38},
keywords = {World model, model-based RL, video generation, embodied environment, autonomous driving, robots, social simulacra}
}
```

<a id="cite-doi:10.1177/02783649261488980"></a>

## doi:10.1177/02783649261488980

```bibtex
@article{doi:10.1177/02783649261488980,
author = {Bohan Hou and Gen Li and Jindou Jia and Tuo An and Xinying Guo and Sicong Leng and Haoran Geng and Yanjie Ze and Tatsuya Harada and Philip Torr and Oier Mees and Marc Pollefeys and Zhuang Liu and Jiajun Wu and Pieter Abbeel and Jitendra Malik and Yilun Du and Jianfei Yang},
title ={World model for robot learning: A comprehensive survey},

journal = {The International Journal of Robotics Research},
volume = {0},
number = {0},
pages = {02783649261488980},
year = {2026},
doi = {10.1177/02783649261488980},

URL = { 
    
        https://doi.org/10.1177/02783649261488980
    
    

},
eprint = { 
    
        https://doi.org/10.1177/02783649261488980
    
    

}
,
    abstract = { World models, which are predictive representations of how environments evolve under actions, have become a central component of robot learning. They support policy learning, planning, simulation, evaluation, data generation, and have advanced rapidly with the rise of foundation models and large-scale video generation. However, the literature remains fragmented across architectures, functional roles, and embodied application domains. To address this gap, we present a comprehensive review of world models from a robot-learning perspective. We examine how world models are coupled with robot policies, how they serve as learned simulators for reinforcement learning and evaluation, and how robotic video world models have progressed from imagination-based generation to controllable, structured, and foundation-scale formulations. We further summarize representative datasets, benchmarks, and evaluation protocols. Overall, this survey systematically reviews the rapidly growing literature on world models for robot learning, clarifies key paradigms and applications, and highlights major challenges and future directions for predictive modeling in embodied agents. To facilitate continued access to newly emerging works, benchmarks, and resources, we will maintain and regularly update the accompanying GitHub repository on https://github.com/NTUMARS/Awesome-World-Model-for-Robotics-Policy alongside this survey. }
}
```

<a id="cite-Corbett1994"></a>

## Corbett1994

```bibtex
@Article{Corbett1994,
author="Corbett, Albert T.
and Anderson, John R.",
title="Knowledge tracing: Modeling the acquisition of procedural knowledge",
journal="User Modeling and User-Adapted Interaction",
year="1994",
month="Dec",
day="01",
volume="4",
number="4",
pages="253--278",
abstract="This paper describes an effort to model students' changing knowledge state during skill acquisition. Students in this research are learning to write short programs with the ACT Programming Tutor (APT). APT is constructed around a production rule cognitive model of programming knowledge, called theideal student model. This model allows the tutor to solve exercises along with the student and provide assistance as necessary. As the student works, the tutor also maintains an estimate of the probability that the student has learned each of the rules in the ideal model, in a process calledknowledge tracing. The tutor presents an individualized sequence of exercises to the student based on these probability estimates until the student has `mastered' each rule. The programming tutor, cognitive model and learning and performance assumptions are described. A series of studies is reviewed that examine the empirical validity of knowledge tracing and has led to modifications in the process. Currently the model is quite successful in predicting test performance. Further modifications in the modeling process are discussed that may improve performance levels.",
issn="1573-1391",
doi="10.1007/BF01099821",
url="https://doi.org/10.1007/BF01099821"
}
```

<a id="cite-NIPS2015_bac9162b"></a>

## NIPS2015_bac9162b

```bibtex
@inproceedings{NIPS2015_bac9162b,
 author = {Piech, Chris and Bassen, Jonathan and Huang, Jonathan and Ganguli, Surya and Sahami, Mehran and Guibas, Leonidas and Sohl-Dickstein, Jascha},
 booktitle = {Advances in Neural Information Processing Systems},
 editor = {C. Cortes and N. Lawrence and D. Lee and M. Sugiyama and R. Garnett},
 pages = {},
 publisher = {Curran Associates, Inc.},
 title = {Deep Knowledge Tracing},
 url = {https://proceedings.neurips.cc/paper_files/paper/2015/file/bac9162b47c56fc8a4d2a519803d51b3-Paper.pdf},
 volume = {28},
 year = {2015}
}
```

<a id="cite-10.1007/978-3-319-39583-8_20"></a>

## 10.1007/978-3-319-39583-8_20

```bibtex
@InProceedings{10.1007/978-3-319-39583-8_20,
author="Lin, Chen
and Chi, Min",
editor="Micarelli, Alessandro
and Stamper, John
and Panourgia, Kitty",
title="Intervention-BKT: Incorporating Instructional Interventions into Bayesian Knowledge Tracing",
booktitle="Intelligent Tutoring Systems",
year="2016",
publisher="Springer International Publishing",
address="Cham",
pages="208--218",
abstract="Bayesian Knowledge Tracing (BKT) is one of the most widely adopted student modeling methods in Intelligent Tutoring Systems (ITSs). Conventional BKT mainly leverages sequences of observations (e.g. correct, incorrect) from student-system interaction log files to infer student latent knowledge states (e.g. unlearned, learned). However, the model does not take into account the instructional interventions that generate those observations. On the other hand, we hypothesized that various types of instructional interventions can impact student's latent states differently. Therefore, we proposed a new student model called Intervention-Bayesian Knowledge Tracing (Intervention-BKT). Our results showed the new model outperforms conventional BKT and two factor analysis based alternatives: Additive Factor Model (AFM) and Instructional Factor Model (IFM); moreover, the learned parameters of Intervention-BKT can recommend adaptive pedagogical policies.",
isbn="978-3-319-39583-8"
}
```

<a id="cite-https://doi.org/10.1111/cogs.12290"></a>

## https://doi.org/10.1111/cogs.12290

```bibtex
@article{https://doi.org/10.1111/cogs.12290,
author = {Rafferty, Anna N. and Brunskill, Emma and Griffiths, Thomas L. and Shafto, Patrick},
title = {Faster Teaching via POMDP Planning},
journal = {Cognitive Science},
volume = {40},
number = {6},
pages = {1290-1332},
keywords = {Automated teaching, Partially observable Markov decision process, Concept learning},
doi = {https://doi.org/10.1111/cogs.12290},
url = {https://onlinelibrary.wiley.com/doi/abs/10.1111/cogs.12290},
eprint = {https://onlinelibrary.wiley.com/doi/pdf/10.1111/cogs.12290},
abstract = {Abstract Human and automated tutors attempt to choose pedagogical activities that will maximize student learning, informed by their estimates of the student's current knowledge. There has been substantial research on tracking and modeling student learning, but significantly less attention on how to plan teaching actions and how the assumed student model impacts the resulting plans. We frame the problem of optimally selecting teaching actions using a decision-theoretic approach and show how to formulate teaching as a partially observable Markov decision process planning problem. This framework makes it possible to explore how different assumptions about student learning and behavior should affect the selection of teaching actions. We consider how to apply this framework to concept learning problems, and we present approximate methods for finding optimal teaching actions, given the large state and action spaces that arise in teaching. Through simulations and behavioral experiments, we explore the consequences of choosing teacher actions under different assumed student models. In two concept-learning tasks, we show that this technique can accelerate learning relative to baseline performance.},
year = {2016}
}
```

<a id="cite-Matsuda2015"></a>

## Matsuda2015

```bibtex
@Article{Matsuda2015,
author="Matsuda, Noboru
and Cohen, William W.
and Koedinger, Kenneth R.",
title="Teaching the Teacher: Tutoring SimStudent Leads to More Effective Cognitive Tutor Authoring",
journal="International Journal of Artificial Intelligence in Education",
year="2015",
month="Mar",
day="01",
volume="25",
number="1",
pages="1--34",
abstract="SimStudent is a machine-learning agent initially developed to help novice authors to create cognitive tutors without heavy programming. Integrated into an existing suite of software tools called Cognitive Tutor Authoring Tools (CTAT), SimStudent helps authors to create an expert model for a cognitive tutor by tutoring SimStudent on how to solve problems. There are two different ways to author an expert model with SimStudent. In the context of Authoring by Tutoring, the author interactively tutors SimStudent by posing problems to SimStudent, providing feedback on the steps performed by SimStudent, and also demonstrating steps as a response to SimStudent’s hint requests when SimStudent cannot perform steps correctly. In the context of Authoring by Demonstration, the author demonstrates solution steps, and SimStudent attempts to induce underlying domain principles by generalizing those worked-out examples. We conducted evaluation studies to investigate which authoring strategy better facilitates authoring and found two key results. First, the expert model generated with Authoring by Tutoring is better and has higher accuracy while maintaining the same level of completeness than the one generated with Authoring by Demonstration. The reason for this better accuracy is that the expert model generated by tutoring benefits from negative feedback provided for SimStudent’s incorrect production applications. Second, authoring by Tutoring requires less time than Authoring by Demonstration. This enhanced authoring efficiency is partially because (a) when Authoring by Demonstration, the author needs to test the quality of the expert model, whereas the formative assessment of the expert model is done naturally by observing SimStudent’s performance when Authoring by Tutoring, and (b) the number of steps that need to be demonstrated during tutoring decreases as learning progresses.",
issn="1560-4306",
doi="10.1007/s40593-014-0020-1",
url="https://doi.org/10.1007/s40593-014-0020-1"
}
```

<a id="cite-zhang-etal-2025-simulating"></a>

## zhang-etal-2025-simulating

```bibtex
@inproceedings{zhang-etal-2025-simulating,
    title = "Simulating Classroom Education with {LLM}-Empowered Agents",
    author = "Zhang, Zheyuan  and
      Zhang-Li, Daniel  and
      Yu, Jifan  and
      Gong, Linlu  and
      Zhou, Jinchang  and
      Hao, Zhanxin  and
      Jiang, Jianxiao  and
      Cao, Jie  and
      Liu, Huiqin  and
      Liu, Zhiyuan  and
      Hou, Lei  and
      Li, Juanzi",
    editor = "Chiruzzo, Luis  and
      Ritter, Alan  and
      Wang, Lu",
    booktitle = "Proceedings of the 2025 Conference of the Nations of the {A}mericas Chapter of the {A}ssociation for {C}omputational {L}inguistics: Human Language Technologies (Volume 1: Long Papers)",
    month = apr,
    year = "2025",
    address = "Albuquerque, New Mexico",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.naacl-long.520/",
    doi = "10.18653/v1/2025.naacl-long.520",
    pages = "10364--10379",
    ISBN = "979-8-89176-189-6"
}
```

<a id="cite-yang2026studentsimtrainingllmbasedstudent"></a>

## yang2026studentsimtrainingllmbasedstudent

```bibtex
@misc{yang2026studentsimtrainingllmbasedstudent,
      title={StudentSim: Training LLM-based Student Simulators}, 
      author={Ke Yang and Chenglong Wang and Michel Galley and Chandan Singh and Jeevana Priya Inala and ChengXiang Zhai and Jianfeng Gao},
      year={2026},
      eprint={2609.01591},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2609.01591}, 
}
```

<a id="cite-Wei_2026_CVPR"></a>

## Wei_2026_CVPR

```bibtex
@InProceedings{Wei_2026_CVPR,
    author    = {Wei, Jingxuan and Jia, Caijun and Chen, Qi and He, Honghao and Sun, Linzhuang and He, Conghui and Wu, Lijun and Yu, Bihui and Tan, Cheng},
    title     = {Geoint-R1: Formalizing Multimodal Geometric Reasoning with Dynamic Auxiliary Constructions},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
    month     = {June},
    year      = {2026},
    pages     = {2547-2556}
}
```

<a id="cite-Wei_2026_CVPR_GGBench"></a>

## Wei_2026_CVPR_GGBench

```bibtex
@InProceedings{Wei_2026_CVPR_GGBench,
    author    = {Wei, Jingxuan and Jia, Caijun and Bai, Xi and Xu, Xinglong and Li, Siyuan and Sun, Linzhuang and Yu, Bihui and He, Conghui and Wu, Lijun and Tan, Cheng},
    title     = {GGBench: A Geometric Generative Reasoning Benchmark for Unified Multimodal Models},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
    month     = {June},
    year      = {2026},
    pages     = {5199-5210}
}
```

<a id="cite-NEURIPS2022_75ca2b23"></a>

## NEURIPS2022_75ca2b23

```bibtex
@inproceedings{NEURIPS2022_75ca2b23,
 author = {Liu, Zitao and Liu, Qiongqiong and Chen, Jiahao and Huang, Shuyan and Tang, Jiliang and Luo, Weiqi},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/068431-1347},
 editor = {S. Koyejo and S. Mohamed and A. Agarwal and D. Belgrave and K. Cho and A. Oh},
 pages = {18542--18555},
 publisher = {Curran Associates, Inc.},
 title = {pyKT: A Python Library to Benchmark Deep Learning based Knowledge Tracing Models},
 url = {https://proceedings.neurips.cc/paper_files/paper/2022/file/75ca2b23d9794f02a92449af65a57556-Paper-Datasets_and_Benchmarks.pdf},
 volume = {35},
 year = {2022}
}
```

<a id="cite-scarlatos-etal-2026-simulated"></a>

## scarlatos-etal-2026-simulated

```bibtex
@inproceedings{scarlatos-etal-2026-simulated,
    title = "Simulated Students in Tutoring Dialogues: Substance or Illusion?",
    author = "Scarlatos, Alexander  and
      Lee, Jaewook  and
      Woodhead, Simon  and
      Lan, Andrew",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.1960/",
    doi = "10.18653/v1/2026.acl-long.1960",
    pages = "42349--42385",
    ISBN = "979-8-89176-390-6"
}
```

<a id="cite-Wang_Liu_Chen_Huang_Chen_Yin_Huang_Wang_2020"></a>

## Wang_Liu_Chen_Huang_Chen_Yin_Huang_Wang_2020

```bibtex
@article{Wang_Liu_Chen_Huang_Chen_Yin_Huang_Wang_2020, title={Neural Cognitive Diagnosis for Intelligent Education Systems}, volume={34}, url={https://ojs.aaai.org/index.php/AAAI/article/view/6080}, DOI={10.1609/aaai.v34i04.6080}, abstractNote={&amp;lt;p&amp;gt;Cognitive diagnosis is a fundamental issue in intelligent education, which aims to discover the proficiency level of students on specific knowledge concepts. Existing approaches usually mine linear interactions of student exercising process by manual-designed function (e.g., logistic function), which is not sufficient for capturing complex relations between students and exercises. In this paper, we propose a general Neural Cognitive Diagnosis (NeuralCD) framework, which incorporates neural networks to learn the complex exercising interactions, for getting both accurate and interpretable diagnosis results. Specifically, we project students and exercises to factor vectors and leverage multi neural layers for modeling their interactions, where the monotonicity assumption is applied to ensure the interpretability of both factors. Furthermore, we propose two implementations of NeuralCD by specializing the required concepts of each exercise, i.e., the NeuralCDM with traditional Q-matrix and the improved NeuralCDM+ exploring the rich text content. Extensive experimental results on real-world datasets show the effectiveness of NeuralCD framework with both accuracy and interpretability.&amp;lt;/p&amp;gt;}, number={04}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Wang, Fei and Liu, Qi and Chen, Enhong and Huang, Zhenya and Chen, Yuying and Yin, Yu and Huang, Zai and Wang, Shijin}, year={2020}, month={Apr.}, pages={6153–6161} }
```

<a id="cite-Cheng_Du_Li_Ni_Tan_Xu_Ni_2025"></a>

## Cheng_Du_Li_Ni_Tan_Xu_Ni_2025

```bibtex
@article{Cheng_Du_Li_Ni_Tan_Xu_Ni_2025, title={Uncertainty-aware Knowledge Tracing}, volume={39}, url={https://ojs.aaai.org/index.php/AAAI/article/view/35007}, DOI={10.1609/aaai.v39i27.35007}, abstractNote={Knowledge Tracing (KT) is crucial in education assessment, which focuses on depicting students’ learning states and assessing students’ mastery of subjects. With the rise of modern online learning platforms, particularly massive open online courses (MOOCs), an abundance of interaction data has greatly advanced the development of the KT technology. Previous research commonly adopts deterministic representation to capture students’ knowledge states, which neglects the uncertainty during student interactions and thus fails to model the true knowledge state in learning process. In light of this, we propose an Uncertainty-Aware Knowledge Tracing model (UKT) which employs stochastic distribution embeddings to represent the uncertainty in student interactions, with a Wasserstein self-attention mechanism designed to capture the transition of state distribution in student learning behaviors. Additionally, we introduce the aleatory uncertainty-aware contrastive learning loss, which strengthens the model’s robustness towards different types of uncertainties. Extensive experiments on six real-world datasets demonstrate that UKT not only significantly surpasses existing deep learning-based models in KT prediction, but also shows unique advantages in handling the uncertainty of student interactions.}, number={27}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Cheng, Weihua and Du, Hanwen and Li, Chunxiao and Ni, Ersheng and Tan, Liangdi and Xu, Tianqi and Ni, Yongxin}, year={2025}, month={Apr.}, pages={27905–27913} }
```

<a id="cite-2026.EDM.full-papers.153"></a>

## 2026.EDM.full-papers.153

```bibtex
@inproceedings{2026.EDM.full-papers.153,
 abstract = {Accurately tracing a learner’s knowledge state is a central challenge in many applications as it directly impacts educational downstream tasks such as recommendation, dropout prediction, and next-question correctness prediction. Prior research in learner modeling and knowledge tracing has shown that incorporating domain structure leads to more accurate estimates of learner knowledge, while parallel work has demonstrated that explicitly modeling epistemic uncertainty improves performance on these tasks. However, these two research directions have largely been explored independently. In particular, existing approaches rarely propagate uncertainty beyond the level at which learner evidence is directly observed, and domain-informed propagation strategies typically ignore uncertainty altogether.
In this paper, we propose KT-DUSL, an uncertainty-aware learner model that jointly represents knowledge mastery, epistemic uncertainty, and domain structure within a unified framework. Building on subjective logic, we introduce a novel propagation policy that diffuses both mastery and uncertainty across the domain structure.
This policy enables the model to better handle sparse interaction data.
We evaluate KT-DUSL on large-scale datasets and show that propagating uncertainty through the domain structure yields improvements in next-question correctness prediction over uncertainty-agnostic and non-propagation-based baselines.},
 address = {Seoul, Republic of Korea},
 author = {Rania Ait Chabane and Armelle Brun and Azim Roussanaly},
 booktitle = {Proceedings of the 19th International Conference on Educational Data Mining},
 doi = {10.5281/zenodo.21040060},
 editor = {Anthony Botelho and Maria Mercedes T. Rodrigo and Adish Singla and Hiroaki Ogata and Hyojeong So and Young Hoan Cho},
 isbn = {978-1-7336736-7-9},
 month = {June},
 pages = {18--28},
 publisher = {International Educational Data Mining Society},
 title = {A New Domain-Informed Learner Model with Uncertainty-Aware Knowledge Mastery Propagation},
 year = {2026}
}
```

<a id="cite-settles-meeder-2016-trainable"></a>

## settles-meeder-2016-trainable

```bibtex
@inproceedings{settles-meeder-2016-trainable,
    title = "A Trainable Spaced Repetition Model for Language Learning",
    author = "Settles, Burr  and
      Meeder, Brendan",
    editor = "Erk, Katrin  and
      Smith, Noah A.",
    booktitle = "Proceedings of the 54th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = aug,
    year = "2016",
    address = "Berlin, Germany",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/P16-1174/",
    doi = "10.18653/v1/P16-1174",
    pages = "1848--1858"
}
```

<a id="cite-liu-etal-2022-open"></a>

## liu-etal-2022-open

```bibtex
@inproceedings{liu-etal-2022-open,
    title = "Open-ended Knowledge Tracing for Computer Science Education",
    author = "Liu, Naiming  and
      Wang, Zichao  and
      Baraniuk, Richard  and
      Lan, Andrew",
    editor = "Goldberg, Yoav  and
      Kozareva, Zornitsa  and
      Zhang, Yue",
    booktitle = "Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing",
    month = dec,
    year = "2022",
    address = "Abu Dhabi, United Arab Emirates",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.emnlp-main.254/",
    doi = "10.18653/v1/2022.emnlp-main.254",
    pages = "3849--3862"
}
```

<a id="cite-li-etal-2025-cikt"></a>

## li-etal-2025-cikt

```bibtex
@inproceedings{li-etal-2025-cikt,
    title = "{CIKT}: A Collaborative and Iterative Knowledge Tracing Framework with Large Language Models",
    author = "Li, Runze  and
      Wu, Siyu  and
      Wang, Jun  and
      Zhang, Wei",
    editor = "Christodoulopoulos, Christos  and
      Chakraborty, Tanmoy  and
      Rose, Carolyn  and
      Peng, Violet",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-main.975/",
    doi = "10.18653/v1/2025.emnlp-main.975",
    pages = "19321--19334",
    ISBN = "979-8-89176-332-6"
}
```

<a id="cite-wang-etal-2022-scienceworld"></a>

## wang-etal-2022-scienceworld

```bibtex
@inproceedings{wang-etal-2022-scienceworld,
    title = "{S}cience{W}orld: Is your Agent Smarter than a 5th Grader?",
    author = "Wang, Ruoyao  and
      Jansen, Peter  and
      C{\^o}t{\'e}, Marc-Alexandre  and
      Ammanabrolu, Prithviraj",
    editor = "Goldberg, Yoav  and
      Kozareva, Zornitsa  and
      Zhang, Yue",
    booktitle = "Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing",
    month = dec,
    year = "2022",
    address = "Abu Dhabi, United Arab Emirates",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.emnlp-main.775/",
    doi = "10.18653/v1/2022.emnlp-main.775",
    pages = "11279--11298"
}
```

<a id="cite-10.1007/978-3-031-98420-4_26"></a>

## 10.1007/978-3-031-98420-4_26

```bibtex
@InProceedings{10.1007/978-3-031-98420-4_26,
author="Weitekamp, Daniel
and N. Siddiqui, Momin
and J. MacLellan, Christopher",
editor="Cristea, Alexandra I.
and Walker, Erin
and Lu, Yu
and Santos, Olga C.
and Isotani, Seiji",
title="TutorGym: A Testbed for Evaluating AI Agents as Tutors and Students",
booktitle="Artificial Intelligence in Education",
year="2025",
publisher="Springer Nature Switzerland",
address="Cham",
pages="361--376",
abstract="Recent improvements in large language model (LLM) performance on academic benchmarks, such as MATH and GSM8K, have emboldened their use as standalone tutors and as simulations of human learning. However, these new applications require more than evaluations of final solution generation. We introduce TutorGym (Website:https://tutorgym.ai; GitHub:Teachable-AI-Lab/tutor_gym) to evaluate these applications more directly. TutorGym is a standard interface for testing artificial intelligence (AI) agents within existing intelligent tutoring systems (ITS) that have been tested and refined in classroom studies, including Cognitive Tutors (CTAT), Apprentice Tutors, and OATutors. TutorGym is more than a simple problem-solution benchmark, it situates AI agents within the interactive interfaces of existing ITSs. At each step of problem-solving, AI agents are asked what they would do as a tutor or as a learner. As tutors, AI agents are prompted to provide tutoring support—such as generating examples, hints, and step-level correctness feedback—which can be evaluated directly against the adaptive step-by-step support provided by existing ITSs. As students, agents directly learn from ITS instruction, and their mistakes and learning trajectories can be compared to student data. TutorGym establishes a common framework for training and evaluating diverse AI agents, including LLMs, computational models of learning, and reinforcement learning agents, within a growing suite of learning environments. Currently, TutorGym includes 223 different tutor domains. In an initial evaluation, we find that current LLMs are poor at tutoring—none did better than chance at labeling incorrect actions, and next-step actions were correct only $$\sim $$∼52–70% of the time–but they could produce remarkably human-like learning curves when trained as students with in-context learning.",
isbn="978-3-031-98420-4"
}
```

<a id="cite-ye2026agentschoolllmpoweredmultiagentsimulation"></a>

## ye2026agentschoolllmpoweredmultiagentsimulation

```bibtex
@misc{ye2026agentschoolllmpoweredmultiagentsimulation,
      title={AgentSchool: An LLM-Powered Multi-Agent Simulation for Education}, 
      author={Yulei Ye and Wenhao Li and Zhong Wen and Yunshu Huang and Yichen Hu and Zifan Wei and Yige Wang and Xinyu Xie and Haoxuan Yang and Yanjun Huang and Ruijia Li and Hong Qian and Yu Song and Bo Jiang and Bingdong Li and Lijun Li and Bo Zhang and Pinlong Cai and Xingcheng Xu and Shuangye Chen and Xia Hu and Liang He and Aimin Zhou and Jingjing Qu and Jing Shao and Xiangfeng Wang},
      year={2026},
      eprint={2605.30144},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2605.30144}, 
}
```

<a id="cite-2026.EDM.full-papers.85"></a>

## 2026.EDM.full-papers.85

```bibtex
@inproceedings{2026.EDM.full-papers.85,
 abstract = {This paper introduces a scalable causal inference framework for estimating the immediate, session-level effects of on-demand human tutoring embedded within adaptive learning systems. Because students seek assistance at moments of difficulty, conventional evaluation is confounded by self-selection and time-varying knowledge states. We address these challenges by integrating principled analytic sample construction with Deep Knowledge Tracing (DKT) to estimate latent mastery, followed by doubly robust estimation using Causal Forests. Applying this framework to over 5,000 middle-school mathematics tutoring sessions, we find that requesting human tutoring increases next-problem correctness by approximately 4 percentage points and accuracy on the subsequent skill encountered by approximately 3 percentage points, suggesting that the effects of tutoring have proximal transfer across knowledge components. These effects are robust to various forms of model specification and potential unmeasured confounders. Notably, these effects exhibit significant heterogeneity across sessions and students, with session-level effect estimates ranging from -20.58pp to +19.95pp. Our follow-up analyses suggest that typical behavioral indicators, such as student talk time, do not consistently correlate with high-impact sessions. Furthermore, treatment effects are larger for students with lower prior mastery, which was true for both higher and lower socioeconomic status students.  This framework offers a rigorous, practical template for the evaluation and continuous improvement of on-demand human tutoring, with direct applications to other forms of on-demand assistance, including emerging AI conversational tutoring interventions.},
 address = {Seoul, Republic of Korea},
 author = {Kirk Vanacore and Danielle R Thomas and Digory Smith and Bibi Groot and Justin Reich and Rene Kizilcec},
 booktitle = {Proceedings of the 19th International Conference on Educational Data Mining},
 doi = {10.5281/zenodo.21039738},
 editor = {Anthony Botelho and Maria Mercedes T. Rodrigo and Adish Singla and Hiroaki Ogata and Hyojeong So and Young Hoan Cho},
 isbn = {978-1-7336736-7-9},
 month = {June},
 pages = {6--17},
 publisher = {International Educational Data Mining Society},
 title = {A Causal Framework for Estimating Heterogeneous Effects of On-Demand Tutoring},
 year = {2026}
}
```

<a id="cite-delaTorre2011"></a>

## delaTorre2011

```bibtex
@Article{delaTorre2011,
author="de la Torre, Jimmy",
title="The Generalized DINA Model Framework",
journal="Psychometrika",
year="2011",
month="Apr",
day="01",
volume="76",
number="2",
pages="179--199",
abstract="The G-DINA (generalized deterministic inputs, noisy “and” gate) model is a generalization of the DINA model with more relaxed assumptions. In its saturated form, the G-DINA model is equivalent to other general models for cognitive diagnosis based on alternative link functions. When appropriate constraints are applied, several commonly used cognitive diagnosis models (CDMs) can be shown to be special cases of the general models. In addition to model formulation, the G-DINA model as a general CDM framework includes a component for item-by-item model estimation based on design and weight matrices, and a component for item-by-item model comparison based on the Wald test. The paper illustrates the estimation and application of the G-DINA model as a framework using real and simulated data. It concludes by discussing several potential implications of and relevant issues concerning the proposed framework.",
issn="1860-0980",
doi="10.1007/s11336-011-9207-7",
url="https://doi.org/10.1007/s11336-011-9207-7"
}
```

<a id="cite-10.1145/3038912.3052580"></a>

## 10.1145/3038912.3052580

```bibtex
@inproceedings{10.1145/3038912.3052580,
author = {Zhang, Jiani and Shi, Xingjian and King, Irwin and Yeung, Dit-Yan},
title = {Dynamic Key-Value Memory Networks for Knowledge Tracing},
year = {2017},
isbn = {9781450349130},
publisher = {International World Wide Web Conferences Steering Committee},
address = {Republic and Canton of Geneva, CHE},
url = {https://doi.org/10.1145/3038912.3052580},
doi = {10.1145/3038912.3052580},
abstract = {Knowledge Tracing (KT) is a task of tracing evolving knowledge state of students with respect to one or more concepts as they engage in a sequence of learning activities. One important purpose of KT is to personalize the practice sequence to help students learn knowledge concepts efficiently. However, existing methods such as Bayesian Knowledge Tracing and Deep Knowledge Tracing either model knowledge state for each predefined concept separately or fail to pinpoint exactly which concepts a student is good at or unfamiliar with. To solve these problems, this work introduces a new model called Dynamic Key-Value Memory Networks (DKVMN) that can exploit the relationships between underlying concepts and directly output a student's mastery level of each concept. Unlike standard memory-augmented neural networks that facilitate a single memory matrix or two static memory matrices, our model has one static matrix called key, which stores the knowledge concepts and the other dynamic matrix called value, which stores and updates the mastery levels of corresponding concepts. Experiments show that our model consistently outperforms the state-of-the-art model in a range of KT datasets. Moreover, the DKVMN model can automatically discover underlying concepts of exercises typically performed by human annotations and depict the changing knowledge state of a student.},
booktitle = {Proceedings of the 26th International Conference on World Wide Web},
pages = {765–774},
numpages = {10},
keywords = {massive open online courses, knowledge tracing, dynamic key-value memory networks, deep learning},
location = {Perth, Australia},
series = {WWW '17}
}
```

<a id="cite-pandey2019sakt"></a>

## pandey2019sakt

```bibtex
@inproceedings{pandey2019sakt,
  title={A Self-Attentive Model for Knowledge Tracing},
  author={Pandey, Shalini and Karypis, George},
  booktitle={Proceedings of the 12th International Conference on Educational Data Mining},
  pages={384--389},
  year={2019},
  url={https://files.eric.ed.gov/fulltext/ED599186.pdf}
}
```

<a id="cite-10.1145/3394486.3403282"></a>

## 10.1145/3394486.3403282

```bibtex
@inproceedings{10.1145/3394486.3403282,
author = {Ghosh, Aritra and Heffernan, Neil and Lan, Andrew S.},
title = {Context-Aware Attentive Knowledge Tracing},
year = {2020},
isbn = {9781450379984},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3394486.3403282},
doi = {10.1145/3394486.3403282},
abstract = {Knowledge tracing (KT) refers to the problem of predicting future learner performance given their past performance in educational applications. Recent developments in KT using flexible deep neural network-based models excel at this task. However, these models often offer limited interpretability, thus making them insufficient for personalized learning, which requires using interpretable feedback and actionable recommendations to help learners achieve better learning outcomes. In this paper, we propose attentive knowledge tracing (AKT), which couples flexible attention-based neural network models with a series of novel, interpretable model components inspired by cognitive and psychometric models. AKT uses a novel monotonic attention mechanism that relates a learner's future responses to assessment questions to their past responses; attention weights are computed using exponential decay and a context-aware relative distance measure, in addition to the similarity between questions. Moreover, we use the Rasch model to regularize the concept and question embeddings; these embeddings are able to capture individual differences among questions on the same concept without using an excessive number of parameters. We conduct experiments on several real-world benchmark datasets and show that AKT outperforms existing KT methods (by up to $6\%$ in AUC in some cases) on predicting future learner responses. We also conduct several case studies and show that AKT exhibits excellent interpretability and thus has potential for automated feedback and personalization in real-world educational settings.},
booktitle = {Proceedings of the 26th ACM SIGKDD International Conference on Knowledge Discovery \& Data Mining},
pages = {2330–2339},
numpages = {10},
keywords = {item response theory, knowledge tracing, monotonic attention, personalized learning},
location = {Virtual Event, CA, USA},
series = {KDD '20}
}
```

<a id="cite-liu2023simplekt"></a>

## liu2023simplekt

```bibtex
@inproceedings{
liu2023simplekt,
title={simple{KT}: A Simple But Tough-to-Beat Baseline for Knowledge Tracing},
author={Zitao Liu and Qiongqiong Liu and Jiahao Chen and Shuyan Huang and Weiqi Luo},
booktitle={The Eleventh International Conference on Learning Representations },
year={2023},
url={https://openreview.net/forum?id=9HiGqC9C-KA}
}
```

<a id="cite-10.1145/3543507.3583255"></a>

## 10.1145/3543507.3583255

```bibtex
@inproceedings{10.1145/3543507.3583255,
author = {Yin, Yu and Dai, Le and Huang, Zhenya and Shen, Shuanghong and Wang, Fei and Liu, Qi and Chen, Enhong and Li, Xin},
title = {Tracing Knowledge Instead of Patterns: Stable Knowledge Tracing with Diagnostic Transformer},
year = {2023},
isbn = {9781450394161},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3543507.3583255},
doi = {10.1145/3543507.3583255},
abstract = {Knowledge Tracing (KT) aims at tracing the evolution of the knowledge states along the learning process of a learner. It has become a crucial task for online learning systems to model the learning process of their users, and further provide their users a personalized learning guidance. However, recent developments in KT based on deep neural networks mostly focus on increasing the accuracy of predicting the next performance of students. We argue that current KT modeling, as well as training paradigm, can lead to models tracing patterns of learner’s learning activities, instead of their evolving knowledge states. In this paper, we propose a new architecture, Diagnostic Transformer (DTransformer), along with a new training paradigm, to tackle this challenge. With DTransformer, we build the architecture from question-level to knowledge-level, explicitly diagnosing learner’s knowledge proficiency from each question mastery states. We also propose a novel training algorithm based on contrastive learning that focuses on maintaining the stability of the knowledge state diagnosis. Through extensive experiments, we will show that with its understanding of knowledge state evolution, DTransformer achieves a better performance prediction accuracy and more stable knowledge state tracing results. We will also show that DTransformer is less sensitive to specific patterns with case study. We open-sourced our code and data at https://github.com/yxonic/DTransformer.},
booktitle = {Proceedings of the ACM Web Conference 2023},
pages = {855–864},
numpages = {10},
keywords = {DTransformer, contrastive learning, knowledge tracing},
location = {Austin, TX, USA},
series = {WWW '23}
}
```

<a id="cite-Hou_Li_Guo_Liu_Tian_Luo_Luo_2025"></a>

## Hou_Li_Guo_Liu_Tian_Luo_Luo_2025

```bibtex
@article{Hou_Li_Guo_Liu_Tian_Luo_Luo_2025, title={Cognitive Fluctuations Enhanced Attention Network for Knowledge Tracing}, volume={39}, url={https://ojs.aaai.org/index.php/AAAI/article/view/33562}, DOI={10.1609/aaai.v39i13.33562}, abstractNote={Knowledge tracing (KT) involves using the historical records of student-learning interactions to anticipate their performance on forthcoming questions. Central to this process is the modeling of human cognition to gain deeper insights into how knowledge is acquired and retained. Human cognition is characterized by two key features: long-term cognitive trends, reflecting the gradual accumulation and stabilization of knowledge over time, and short-term cognitive fluctuations, which arise from transient factors such as forgetting or momentary lapses in attention. Although existing attention-based KT models effectively capture long-term cognitive trends, they often fail to adequately address short-term cognitive fluctuations. These limitations lead to overly smoothed cognitive features and reduced model performance, especially when the test data length exceeds the training data length. To address these problems, we propose FlucKT, a novel short-term cognitive fluctuations enhanced attention network for KT tasks. FlucKT improves the attention mechanism in two ways: First, by using a decomposition-based layer with causal convolution to separate and dynamically reweight long-term and short-term cognitive features. Second, by introducing a kernelized bias attention score penalty to enhance focus on short-term fluctuations, improving length generalization capabilities. Our contributions are validated through extensive experiments on three real-world datasets, demonstrating significant improvements in length generalization and prediction performance.}, number={13}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Hou, Mingliang and Li, Xueyi and Guo, Teng and Liu, Zitao and Tian, Mi and Luo, Renqiang and Luo, Weiqi}, year={2025}, month={Apr.}, pages={14265–14273} }
```

<a id="cite-10.1145/3736576"></a>

## 10.1145/3736576

```bibtex
@article{10.1145/3736576,
author = {Lv, Xiangwei and Wang, Guifeng and Chen, Jingyuan and Su, Hejian and Dong, Zhiang and Zhu, Yumeng and Liao, Beishui and Wu, Fei},
title = {Debiased Cognition Representation Learning for Knowledge Tracing},
year = {2025},
issue_date = {September 2025},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {43},
number = {5},
issn = {1046-8188},
url = {https://doi.org/10.1145/3736576},
doi = {10.1145/3736576},
abstract = {Knowledge tracing (KT) is a fundamental task in intelligent education aimed at tracking students’ knowledge status and predicting their performance on new questions. The primary challenge in KT is accurately inferring a high-quality representation of students’ knowledge state that effectively captures their understanding of questions. However, existing methods are typically developed under the assumption that students’ behaviors directly reflect their knowledge state, which may not hold true especially in online learning scenarios. Abnormal behaviors exhibited by students, such as guessing and plagiarism, can introduce biases into the data, making it difficult to accurately assess students’ true knowledge state. To address this limitation, we propose a novel DebiAsed Cognition rEpresentation (DACE) modeling approach. This approach introduces a novel adversarial training strategy based on information bottleneck theory to obtain a debiased knowledge state representation that retains only the most reliable information for accurately predicting students’ performance on new questions. Moreover, we design a novel contrastive learning module through embedding-based augmentation to further enhance the robustness and generalizability of the learned knowledge state representation. We conduct extensive experiments on three public KT datasets and the newly released dataset BaiPy to demonstrate the superiority of our model over strong baselines, particularly when confronted with biased data. Our code and datasets are available at .},
journal = {ACM Trans. Inf. Syst.},
month = jul,
articleno = {127},
numpages = {30},
keywords = {Knowledge tracing, debiased Knowledge State, contrastive learning, information bottleneck}
}
```

<a id="cite-LI2026129658"></a>

## LI2026129658

```bibtex
@article{LI2026129658,
title = {Interpretable knowledge tracing with dual-level knowledge states},
journal = {Expert Systems with Applications},
volume = {298},
pages = {129658},
year = {2026},
issn = {0957-4174},
doi = {https://doi.org/10.1016/j.eswa.2025.129658},
url = {https://www.sciencedirect.com/science/article/pii/S0957417425032737},
author = {Yanting Li and Tao Zhou and Tianyu Cai and Shenggen Ju},
keywords = {Educational data mining, Knowledge tracking, Knowledge state representation, Interpretable},
abstract = {Knowledge Tracing (KT) is a critical technology for achieving personalized learning. It estimates learners’ knowledge states and predicts future performance using historical interaction data. Despite recent advances, two significant challenges remain. First, the accuracy of knowledge state modeling is limited by the insufficient fusion of multi-scale information across temporal and spatial dimensions. Second, a trade-off persists between improving predictive performance and enhancing interpretability. This paper proposes an interpretable knowledge tracing method based on dual-level knowledge states (DIKT) to address these challenges. From the temporal perspective, DIKT incorporates a forgetting-aware RoLinear Transformer and a semantic similarity-based review mechanism to model learners’ problem-level knowledge states. From the spatial perspective, it leverages a Knowledge Concept (KC) relational graph to propagate influence among related KCs and dynamically update learners’ concept-level knowledge states through three sequential learning phases: forgetting, aggregation, and updating. Student performance is predicted using a two-parameter Item Response Theory (IRT) model, which incorporates guess and slip parameters to account for response anomalies. We conduct extensive comparisons between DIKT and 20 state-of-the-art KT models on five widely used public datasets. Experimental results demonstrate that DIKT achieves superior performance while preserving interpretability, highlighting its practical potential for real-world educational applications. The code is available at https://github.com/ting214/DIKT.}
}
```

<a id="cite-ZHOU2026115715"></a>

## ZHOU2026115715

```bibtex
@article{ZHOU2026115715,
title = {Dual-domain knowledge fusion for interpretable knowledge tracing},
journal = {Knowledge-Based Systems},
volume = {340},
pages = {115715},
year = {2026},
issn = {0950-7051},
doi = {https://doi.org/10.1016/j.knosys.2026.115715},
url = {https://www.sciencedirect.com/science/article/pii/S0950705126004557},
author = {Tao Zhou and Guilin Li and Yanting Li and Renyue Zhang and Shenggen Ju},
keywords = {Knowledge tracing, Knowledge state representation, Interpretability, Educational data mining},
abstract = {Knowledge Tracing (KT) aims to infer students’ mastery of knowledge concepts by analyzing their interaction sequences within intelligent tutoring systems. However, existing deep learning-based KT (DLKT) models primarily focus on interaction-domain information (e.g., questions and responses) while the behavior-domain features (e.g., answer time, number of attempts and hints) that embed rich cognitive cues are often treated merely as auxiliary attributes or as external factors influencing knowledge states. This insufficient exploitation limits the model’s ability to characterize knowledge mastery from multiple perspectives and weakens its potential for interpretability and performance. To overcome these limitations, we propose a novel Dual-Domain Knowledge Fusion for Interpretable Knowledge Tracing (DFIKT) model that systematically captures the dynamic evolution of learners’ knowledge states from both interaction and behavior domains. Specifically, a trainable behavioral factor quantification mechanism is designed to characterize individualized behavioral patterns under the same question, thereby constructing behavior-domain knowledge representations. A gated-attention fusion module is then introduced to effectively integrate and complement the interaction- and behavior-domain knowledge states. Furthermore, we develop a concept-level knowledge extraction mechanism based on an autoencoder and the knowledge accumulation assumption, enabling fine-grained cognitive diagnosis. Finally, an interpretable monotonic response prediction module is incorporated, which combines the interpretability of Item Response Theory with the expressive power of neural networks to ensure reliable and cognitively consistent predictions. Comprehensive experiments on four public benchmark datasets demonstrate that DFIKT not only achieves superior prediction accuracy compared with state-of-the-art DLKT models, but also provides deeper insights into the intrinsic dependency between behavioral features and knowledge states.}
}
```

<a id="cite-duan-etal-2026-microc"></a>

## duan-etal-2026-microc

```bibtex
@inproceedings{duan-etal-2026-microc,
    title = "{M}icro{C}-{KT}: Modeling Community Effect via Learning Micro-Environment for Evidence-Grounded Explainable Knowledge Tracing",
    author = "Duan, Zhiyi  and
      Shi, Zixing  and
      Jia, Bing  and
      Wang, Qi",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.1182/",
    doi = "10.18653/v1/2026.acl-long.1182",
    pages = "25781--25803",
    ISBN = "979-8-89176-390-6"
}
```

<a id="cite-NI2026116071"></a>

## NI2026116071

```bibtex
@article{NI2026116071,
title = {Interpretable knowledge tracing via explicit–implicit alignment},
journal = {Knowledge-Based Systems},
volume = {344},
pages = {116071},
year = {2026},
issn = {0950-7051},
doi = {https://doi.org/10.1016/j.knosys.2026.116071},
url = {https://www.sciencedirect.com/science/article/pii/S0950705126007975},
author = {Ersheng Ni and Jiaxin Wang and Jining Luan and Jiacheng Liu and Shuyan Xiong and Sibo Xu and Weihua Cheng and Mengmeng Chen and Yongxin Ni and Youhua Li},
keywords = {Interpretable knowledge tracing, Large language models, Student modeling, Personalized feedback},
abstract = {Interpretability in Knowledge Tracing (KT) is crucial for personalized learning. Current mainstream Deep Learning-based KT (DLKT) achieves strong predictive performance with ID-based representations, but students’ latent knowledge states remain opaque to teachers and learners. Large Language Models (LLMs) can generate human-readable text, but explanations from existing LLM-augmented KT approaches are either detached from the predictive state or insensitive to individual trajectories. To bridge this gap, we propose Interpretable Knowledge Tracing via Explicit–Implicit Alignment (IKT-EIA), which anchors implicit student knowledge representations with LLM-derived explicit textual insights. IKT-EIA consists of: (1) Context-Guided Knowledge Integration (CGKI) uses LLMs to generate trajectory-aware textual knowledge from student metadata; (2) Query-Driven Knowledge State Alignment (QKSA) treats the implicit state as a query to retrieve and fuse explicit semantics, producing an aligned knowledge state that supports subsequent explanation analysis; (3) Personalized Explainability Adaptation (PEA) generates structured and adaptive feedback by reading the aligned state together with raw interaction records, tailoring explanations to students’ evolving mastery. Experiments on benchmark datasets show that IKT-EIA maintains competitive predictive performance while producing state-aware explanations that were found useful in a controlled evaluation setting.}
}
```

<a id="cite-park-etal-2026-tracing"></a>

## park-etal-2026-tracing

```bibtex
@inproceedings{park-etal-2026-tracing,
    title = "Tracing Mathematical Proficiency Through Problem-Solving Processes",
    author = "Park, Jungyang  and
      Kang, Suho  and
      Park, Jaewoo  and
      Kim, Jae Hong  and
      Shin, Jaewoo  and
      Park, Seonjoon  and
      Yu, Youngjae",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {ACL} 2026",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.findings-acl.961/",
    doi = "10.18653/v1/2026.findings-acl.961",
    pages = "19251--19269",
    ISBN = "979-8-89176-395-1"
}
```

<a id="cite-LOONG2024100292"></a>

## LOONG2024100292

```bibtex
@article{LOONG2024100292,
title = {Control knowledge tracing: Modeling students' learning dynamics from a control-theory perspective},
journal = {Computers and Education: Artificial Intelligence},
volume = {7},
pages = {100292},
year = {2024},
issn = {2666-920X},
doi = {https://doi.org/10.1016/j.caeai.2024.100292},
url = {https://www.sciencedirect.com/science/article/pii/S2666920X2400095X},
author = {Cheng Ning Loong and Chih-Chen Chang},
keywords = {Knowledge tracing, Item response theory, Memory retention, Teaching, Control theory},
abstract = {A student's learning system is a system that guides the student's knowledge acquisition process using available learning resources to produce certain learning outcomes that can be evaluated based on the scores of questions in an assessment. Such a learning system is analogous to a control system, which regulates the process of a plant through a controller in order to generate a desired response that can be inferred from sensor measurements. Inspired by this analogy, this study proposes to model the monitoring of students' knowledge acquisition process from a control-theory viewpoint, which is referred to as control knowledge tracing (CtrKT). The proposed CtrKT comprises a dynamic equation that characterizes the temporal variation of students' knowledge states in response to the effects of learning resources and an observation equation that maps their knowledge states to question scores. With this formulation, CtrKT enables tracking students' knowledge states, predicting their assessment performance, and teaching planning. The insights and accuracy of CtrKT in postulating the knowledge acquisition process are analyzed and validated using experimental data from psychology literature and two naturalistic datasets collected from a civil engineering undergraduate course. Results verify the feasibility of using CtrKT to estimate the overall assessment performance of the participants in the psychology experiments and the students in the naturalistic datasets. Lastly, this study explores the use of CtrKT for teaching scheduling and optimization, discusses its modeling issues, and compares it with other knowledge-tracing approaches.}
}
```

<a id="cite-10.1145/3447548.3467237"></a>

## 10.1145/3447548.3467237

```bibtex
@inproceedings{10.1145/3447548.3467237,
author = {Shen, Shuanghong and Liu, Qi and Chen, Enhong and Huang, Zhenya and Huang, Wei and Yin, Yu and Su, Yu and Wang, Shijin},
title = {Learning Process-consistent Knowledge Tracing},
year = {2021},
isbn = {9781450383325},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3447548.3467237},
doi = {10.1145/3447548.3467237},
abstract = {Knowledge tracing (KT), which aims to trace students' changing knowledge state during their learning process, has improved students' learning efficiency in online learning systems. Recently, KT has attracted much research attention due to its critical significance in education. However, most of the existing KT methods pursue high accuracy of student performance prediction but neglect the consistency of students' changing knowledge state with their learning process. In this paper, we explore a new paradigm for the KT task and propose a novel model named Learning Process-consistent Knowledge Tracing (LPKT), which monitors students' knowledge state through directly modeling their learning process. Specifically, we first formalize the basic learning cell as the tuple exercise---answer time---answer. Then, we deeply measure the learning gain as well as its diversity from the difference of the present and previous learning cells, their interval time, and students' related knowledge state. We also design a learning gate to distinguish students' absorptive capacity of knowledge. Besides, we design a forgetting gate to model the decline of students' knowledge over time, which is based on their previous knowledge state, present learning gains, and the interval time. Extensive experimental results on three public datasets demonstrate that LPKT could obtain more reasonable knowledge state in line with the learning process. Moreover, LPKT also outperforms state-of-the-art KT methods on student performance prediction. Our work indicates a potential future research direction for KT, which is of both high interpretability and accuracy.},
booktitle = {Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery \& Data Mining},
pages = {1452–1460},
numpages = {9},
location = {Virtual Event, Singapore},
series = {KDD '21}
}
```

<a id="cite-Bai_Li_Liu_Huang_Tian_Luo_2025"></a>

## Bai_Li_Liu_Huang_Tian_Luo_2025

```bibtex
@article{Bai_Li_Liu_Huang_Tian_Luo_2025, title={Rethinking and Improving Student Learning and Forgetting Processes for Attention based Knowledge Tracing Models}, volume={39}, url={https://ojs.aaai.org/index.php/AAAI/article/view/34998}, DOI={10.1609/aaai.v39i27.34998}, abstractNote={Knowledge tracing (KT) models students’ knowledge states and predicts their future performance based on their historical interaction data. However, attention based KT models struggle to accurately capture diverse forgetting behaviors in ever-growing interaction sequences. First, existing models use uniform time decay matrices, conflating forgetting representations with problem relevance. Second, the fixed-length window prediction paradigm fails to model continuous forgetting processes in expanding sequences. To address these challenges, this paper introduces LefoKT, a unified architecture that enhances attention based KT models by incorporating proposed relative forgetting attention. LefoKT improves forgetting modeling through relative forgetting attention to decouple forgetting patterns from problem relevance. It also enhances attention based KT models’ length extrapolation capability for capturing continuous forgetting processes in ever-growing interaction sequences. Extensive experimental results on three datasets validate the effectiveness of LefoKT.}, number={27}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Bai, Youheng and Li, Xueyi and Liu, Zitao and Huang, Yaying and Tian, Mi and Luo, Weiqi}, year={2025}, month={Apr.}, pages={27822–27830} }
```

<a id="cite-guan-etal-2025-kvfkt"></a>

## guan-etal-2025-kvfkt

```bibtex
@inproceedings{guan-etal-2025-kvfkt,
    title = "{KVFKT}: A New Horizon in Knowledge Tracing with Attention-Based Embedding and Forgetting Curve Integration",
    author = "Guan, Quanlong  and
      Duan, Xiuliang  and
      Bian, Kaiquan  and
      Chen, Guanliang  and
      Huang, Jianbo  and
      Gong, Zhiguo  and
      Fang, Liangda",
    editor = "Rambow, Owen  and
      Wanner, Leo  and
      Apidianaki, Marianna  and
      Al-Khalifa, Hend  and
      Eugenio, Barbara Di  and
      Schockaert, Steven",
    booktitle = "Proceedings of the 31st International Conference on Computational Linguistics",
    month = jan,
    year = "2025",
    address = "Abu Dhabi, UAE",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.coling-main.297/",
    pages = "4399--4409"
}
```

<a id="cite-Tawatsuji2026"></a>

## Tawatsuji2026

```bibtex
@Article{Tawatsuji2026,
author="Tawatsuji, Yoshimasa
and Yamamoto, Sho",
title="Dynamic computational tracking of learners’ knowledge states based on the cognitive diagnostic model",
journal="Behaviormetrika",
year="2026",
month="Jul",
day="01",
volume="53",
number="2",
pages="717--737",
abstract="Knowledge Tracing (KT) estimates a learner’s knowledge state within a given domain based on their response data. Although approaches such as Bayesian modeling and neural-based models have achieved remarkable estimation accuracy, conventional models update the learner’s knowledge state only at the time response data are obtained, thereby preventing the consideration of real-time state changes between responses. In this study, we introduce the concept of continuous time and propose a knowledge tracing method grounded in mechanical dynamics. Experimental results demonstrate that incorporating “indeterminate” evaluations–cases where it cannot be determined whether constraints are considered–enhances the overall validity of state estimation. Despite accounting for such ambiguous states, the proposed model achieves accuracy comparable to Bayesian knowledge tracing methods in predicting learners’ correct response rates.",
issn="1349-6964",
doi="10.1007/s41237-026-00300-0",
url="https://doi.org/10.1007/s41237-026-00300-0"
}
```

<a id="cite-SHA2026114884"></a>

## SHA2026114884

```bibtex
@article{SHA2026114884,
title = {Is there a better way to forget? Modelling memory decay in deep knowledge tracing},
journal = {Knowledge-Based Systems},
volume = {332},
pages = {114884},
year = {2026},
issn = {0950-7051},
doi = {https://doi.org/10.1016/j.knosys.2025.114884},
url = {https://www.sciencedirect.com/science/article/pii/S0950705125019227},
author = {Alyssa Sha and Zhenhui Gu and Bernardo {Pereira Nunes}},
keywords = {Knowledge tracing, Educational data mining, Learning and forgetting, Memory decay, Deep learning},
abstract = {Knowledge acquiring and forgetting are integral components of the student learning process, both of which are critical for Deep Knowledge Tracing (DKT) tasks that leverage students’ historical learning data to forecast future performance using deep learning methods. However, forgetting mechanisms proposed in many DKT models are not grounded in adequate theories and lack clear interpretation. Building on psychological theories, this study focuses on a crucial aspect of modelling forgetting - memory decay - and performs ablation study and comparative analysis of various decay functions in DKT models to investigate the robustness of their implementation of forgetting. Rather than proposing a new model, our goal is to understand how forgetting is manifested in the popular DKT task, identify shortcomings, and highlight potential opportunities to inform the design of new models grounded in forgetting-related theories. Our results show that the wide-adopted Ebbinghaus’s forgetting curve underperforms when replaced by sigmoid and inverse decay functions in some scenarios. We also present a discussion on the factors that influence the models’ performance, including the effects of completely removing forgetting components from DKT models and their computational implications.}
}
```

<a id="cite-Schuetze2025"></a>

## Schuetze2025

```bibtex
@Article{Schuetze2025,
author="Schuetze, Brendan A.
and Yan, Veronica X.
and Carvalho, Paulo F.",
title="Capturing Session-to-Session Dynamics of Learning and Forgetting: Testing the Limits of Knowledge Tracing Models",
journal="International Journal of Artificial Intelligence in Education",
year="2025",
month="Dec",
day="01",
volume="35",
number="6",
pages="3559--3578",
abstract="The development of intelligent tutoring systems and other educational technology necessitated the implementation and development of computational models of student learning. At the foundation of these models is the assumption that they accurately implement and track human cognitive processes. However, the extent to which this assumption is correct requires testing against empirical data. In the current paper, we use data from a large-scale longitudinal lab study to investigate the match between the processes instantiated in the models and human memory and learning processes. When fit to all sessions retrospectively, the selected models of student learning (Bayesian Knowledge Tracing, Bayesian Knowledge Tracing + Forgetting, and Additive Factors Model) capture the qualitative trends of learning across sessions and relatively acceptable fit metrics. However, when the models are used to predict future behavior (time-based cross-validation), as is often the goal in applied contexts, the picture changes considerably. We show that these popular types of student learning models fail to account for basic cognitive principles—the spacing effect, and patterns of forgetting and learning across sessions. In fact, in some instances, having a poor model of human learning and memory may perform as well as having no model of human learning and memory at all.",
issn="1560-4306",
doi="10.1007/s40593-025-00508-3",
url="https://doi.org/10.1007/s40593-025-00508-3"
}
```

<a id="cite-Ruan2024"></a>

## Ruan2024

```bibtex
@Article{Ruan2024,
author="Ruan, Sherry
and Nie, Allen
and Steenbergen, William
and He, Jiayu
and Zhang, J. Q.
and Guo, Meng
and Liu, Yao
and Dang Nguyen, Kyle
and Wang, Catherine Y.
and Ying, Rui
and Landay, James A.
and Brunskill, Emma",
title="Reinforcement learning tutor better supported lower performers in a math task",
journal="Machine Learning",
year="2024",
month="May",
day="01",
volume="113",
number="5",
pages="3023--3048",
abstract="Resource limitations make it challenging to provide all students with one of the most effective educational interventions: personalized instruction. Reinforcement learning could be a pivotal tool to decrease the development costs and enhance the effectiveness of intelligent tutoring software, that aims to provide the right support, at the right time, to a student. Here we illustrate that deep reinforcement learning can be used to provide adaptive pedagogical support to students learning about the concept of volume in a narrative storyline software. Using explainable artificial intelligence tools, we extracted interpretable insights about the pedagogical policy learned and demonstrated that the resulting policy had similar performance in a different student population. Most importantly, in both studies, the reinforcement-learning narrative system had the largest benefit for those students with the lowest initial pretest scores, suggesting the opportunity for AI to adapt and provide support for those most in need.",
issn="1573-0565",
doi="10.1007/s10994-023-06423-9",
url="https://doi.org/10.1007/s10994-023-06423-9"
}
```

<a id="cite-chen-etal-2022-unigeo"></a>

## chen-etal-2022-unigeo

```bibtex
@inproceedings{chen-etal-2022-unigeo,
    title = "{U}ni{G}eo: Unifying Geometry Logical Reasoning via Reformulating Mathematical Expression",
    author = "Chen, Jiaqi  and
      Li, Tong  and
      Qin, Jinghui  and
      Lu, Pan  and
      Lin, Liang  and
      Chen, Chongyu  and
      Liang, Xiaodan",
    editor = "Goldberg, Yoav  and
      Kozareva, Zornitsa  and
      Zhang, Yue",
    booktitle = "Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing",
    month = dec,
    year = "2022",
    address = "Abu Dhabi, United Arab Emirates",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.emnlp-main.218/",
    doi = "10.18653/v1/2022.emnlp-main.218",
    pages = "3313--3323"
}
```

<a id="cite-mouselinos-etal-2024-beyond"></a>

## mouselinos-etal-2024-beyond

```bibtex
@inproceedings{mouselinos-etal-2024-beyond,
    title = "Beyond Lines and Circles: Unveiling the Geometric Reasoning Gap in Large Language Models",
    author = "Mouselinos, Spyridon  and
      Michalewski, Henryk  and
      Malinowski, Mateusz",
    editor = "Al-Onaizan, Yaser  and
      Bansal, Mohit  and
      Chen, Yun-Nung",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2024",
    month = nov,
    year = "2024",
    address = "Miami, Florida, USA",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2024.findings-emnlp.360/",
    doi = "10.18653/v1/2024.findings-emnlp.360",
    pages = "6192--6222"
}
```

<a id="cite-kim2026geobuildbenchbenchmarkinteractiveexecutable"></a>

## kim2026geobuildbenchbenchmarkinteractiveexecutable

```bibtex
@misc{kim2026geobuildbenchbenchmarkinteractiveexecutable,
      title={GeoBuildBench: A Benchmark for Interactive and Executable Geometry Construction from Natural Language}, 
      author={Jinwoong Kim and Rui Yang and Huishuai Zhang},
      year={2026},
      eprint={2605.13167},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2605.13167}, 
}
```

<a id="cite-discovery10226077"></a>

## discovery10226077

```bibtex
@inproceedings{discovery10226077,
       booktitle = {Proceedings of the 17th International Conference on Technology in Mathematics Teaching (ICTMT 17)},
           pages = {211--218},
           title = {Construct or command? Pedagogical decision making in Geogebra versus AI-generated dynamic applets},
            year = {2026},
       publisher = {UCL (University College London)},
         journal = {Proceedings of the 17th International Conference on Technology in Mathematics Teaching (ICTMT 17)},
           month = {April},
          author = {Li, Donglin and Clark-Wilson, Alison and Bretscher, Nicola},
             url = {https://ictmt17.org.uk/access-to-smp/},
        abstract = {This paper explores how mathematics teachers engage with two distinct processes for creating dynamic mathematical visuals: prompting AI tools and constructing resources using GeoGebra. Drawing on data from a series of pre-design professional development (PD) sessions conducted as part of a design-based research project, the study examines teachers' experiences, reflections, and pedagogical decision-making when interacting with both approaches. Findings highlight how GeoGebra construction offered teachers greater control and precision in aligning visuals with learning goals, whereas the AI-prompting process often required substantial iterative refinement to produce usable outputs. The paper offers insight into why GeoGebra remains an efficient and effective tool for designing pedagogically meaningful dynamic mathematical visuals, particularly for complex mathematical topics.},
        keywords = {GeoGebra, artificial intelligence, dynamic mathematics visuals, design-based research,
professional development}
}
```

<a id="cite-NEURIPS2024_13836f25"></a>

## NEURIPS2024_13836f25

```bibtex
@inproceedings{NEURIPS2024_13836f25,
 author = {Jansen, Peter and C\^{o}t\'{e}, Marc-Alexandre and Khot, Tushar and Bransom, Erin and Dalvi Mishra, Bhavana and Majumder, Bodhisattwa Prasad and Tafjord, Oyvind and Clark, Peter},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/079017-0324},
 editor = {A. Globerson and L. Mackey and D. Belgrave and A. Fan and U. Paquet and J. Tomczak and C. Zhang},
 pages = {10088--10116},
 publisher = {Curran Associates, Inc.},
 title = {DiscoveryWorld: A Virtual Environment for Developing and Evaluating Automated Scientific Discovery Agents},
 url = {https://proceedings.neurips.cc/paper_files/paper/2024/file/13836f251823945316ae067350a5c366-Paper-Datasets_and_Benchmarks_Track.pdf},
 volume = {37},
 year = {2024}
}
```

<a id="cite-NEURIPS2023_4b175d84"></a>

## NEURIPS2023_4b175d84

```bibtex
@inproceedings{NEURIPS2023_4b175d84,
 author = {Yang, John and Prabhakar, Akshara and Narasimhan, Karthik and Yao, Shunyu},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/075280-1035},
 editor = {A. Oh and T. Naumann and A. Globerson and K. Saenko and M. Hardt and S. Levine},
 pages = {23826--23854},
 publisher = {Curran Associates, Inc.},
 title = {InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback},
 url = {https://proceedings.neurips.cc/paper_files/paper/2023/file/4b175d846fb008d540d233c188379ff9-Paper-Datasets_and_Benchmarks.pdf},
 volume = {36},
 year = {2023}
}
```

<a id="cite-pmlr-v339-heickal26a"></a>

## pmlr-v339-heickal26a

```bibtex
@InProceedings{pmlr-v339-heickal26a,
  title = 	 {A Classroom Study of LLM-generated Feedback Intervention in Introductory Programming},
  author =       {Heickal, Hasnain and Lan, Andrew},
  booktitle = 	 {Proceedings of the Impactful and Responsible AI Systems for Education Workshop},
  pages = 	 {12--21},
  year = 	 {2026},
  editor = 	 {Basu Mallick, Debshila and Woodhead, Simon and Wang, Zichao and Ananda, Muktha and Burstein, Jill and Murphy, April},
  volume = 	 {339},
  series = 	 {Proceedings of Machine Learning Research},
  month = 	 {28 Jun},
  publisher =    {PMLR},
  pdf = 	 {https://raw.githubusercontent.com/mlresearch/v339/main/assets/heickal26a/heickal26a.pdf},
  url = 	 {https://proceedings.mlr.press/v339/heickal26a.html},
  abstract = 	 {Large language models (LLMs) are increasingly used to provide automated feedback in introductory programming courses, yet empirical evidence from authentic classroom deployments comparing different feedback modalities remains limited. In this work, we present a large-scale classroom study in which AI-generated feedback was deployed through a randomized protocol in an introductory Python programming course. Students received one of three feedback conditions on incorrect submissions: natural language hints, AI-generated failing test cases, or no AI feedback. We release the resulting dataset, \textsc{ProgFeed}, which captures 6{,}693 submissions from 215 consenting students across 17 labs, including feedback conditions, execution-based performance measures, and fine-grained temporal information. Using this data, we analyze learning trajectories, feedback quality, and submission behavior over repeated attempts. We find that natural language feedback is significantly associated with higher completion rates and faster convergence to correct solutions. Test case feedback, by contrast, exhibits heterogeneous effects that depend critically on feedback validity. Our results suggest that the form of AI-generated feedback matters, and that evaluating feedback quality—not just its presence—is essential for understanding its pedagogical impact.}
}
```

<a id="cite-yasir-etal-2026-confirming"></a>

## yasir-etal-2026-confirming

```bibtex
@inproceedings{yasir-etal-2026-confirming,
    title = "Confirming Correct, Missing the Rest: {LLM} Tutoring Agents Struggle Where Feedback Matters Most",
    author = "Yasir, Tahreem  and
      Li, Wenbo  and
      Gilson, Sam  and
      Tithi, Sutapa  and
      Tian, Xiaoyi  and
      Barnes, Tiffany",
    editor = "Kochmar, Ekaterina  and
      Alhafni, Bashar  and
      Bann{\`o}, Stefano  and
      Bexte, Marie  and
      Burstein, Jill  and
      Horbach, Andrea  and
      Laarmann-Quante, Ronja  and
      Tack, Anais  and
      Yaneva, Victoria  and
      Yuan, Zheng",
    booktitle = "Proceedings of the 21st Workshop on Innovative Use of {NLP} for Building Educational Applications ({BEA} 2026)",
    month = jul,
    year = "2026",
    address = "San Diego, California, USA",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.bea-1.56/",
    doi = "10.18653/v1/2026.bea-1.56",
    pages = "819--840",
    ISBN = "979-8-89176-409-5"
}
```

<a id="cite-Rachatasumrit2025"></a>

## Rachatasumrit2025

```bibtex
@Article{Rachatasumrit2025,
author="Rachatasumrit, Napol
and Koedinger, Kenneth R.
and Carvalho, Paulo F.",
title="Evidence and Theory for why the Best Example-Problem Ratio To Optimize Learning Gain Depends on Knowledge Content",
journal="International Journal of Artificial Intelligence in Education",
year="2025",
month="Dec",
day="01",
volume="35",
number="6",
pages="3645--3667",
abstract="Many experiments have demonstrated that more practice testing and less studying of examples produces better learning whereas other experiments show the opposite, that more example study and less practice produces better learning. We present empirical and computational evidence that resolves and explains this apparent inconsistency. We show how a practice testing instructional treatment supports memory learning processes needed for verbatim fact content whereas an example-integrated instructional treatment supports inductive learning processes needed for general skill content. In an experiment comparing both instructional treatments on both types of content, we observe a cross-over interaction such that participants learn verbatim facts better from pure practice testing but learn general skills better from example-integrated practice. We use a computational learning architecture, AL, to create an executable theory that explains and predicts these results. Simulated students developed in AL interactively learn from the materials provided in the same four conditions as human learners and reproduce the same cross-over interaction. We further demonstrate that the benefits of integrated examples for general skill learning are a result of, and thus explained by, AL’s inductive learning mechanisms whereas the benefit of practice for verbatim fact learning result from AL’s memory learning mechanisms.",
issn="1560-4306",
doi="10.1007/s40593-025-00511-8",
url="https://doi.org/10.1007/s40593-025-00511-8"
}
```

<a id="cite-liu-etal-2024-personality"></a>

## liu-etal-2024-personality

```bibtex
@inproceedings{liu-etal-2024-personality,
    title = "Personality-aware Student Simulation for Conversational Intelligent Tutoring Systems",
    author = "Liu, Zhengyuan  and
      Yin, Stella Xin  and
      Lin, Geyu  and
      Chen, Nancy F.",
    editor = "Al-Onaizan, Yaser  and
      Bansal, Mohit  and
      Chen, Yun-Nung",
    booktitle = "Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2024",
    address = "Miami, Florida, USA",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2024.emnlp-main.37/",
    doi = "10.18653/v1/2024.emnlp-main.37",
    pages = "626--642"
}
```

<a id="cite-10.1145/3706598.3714054"></a>

## 10.1145/3706598.3714054

```bibtex
@inproceedings{10.1145/3706598.3714054,
author = {Jin, Hyoungwook and Yoo, Minju and Park, Jeongeon and Lee, Yokyung and Wang, Xu and Kim, Juho},
title = {TeachTune: Reviewing Pedagogical Agents Against Diverse Student Profiles with Simulated Students},
year = {2025},
isbn = {9798400713941},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3706598.3714054},
doi = {10.1145/3706598.3714054},
abstract = {Large language models (LLMs) can empower teachers to build pedagogical conversational agents (PCAs) customized for their students. As students have different prior knowledge and motivation levels, teachers must review the adaptivity of their PCAs to diverse students. Existing chatbot reviewing methods (e.g., direct chat and benchmarks) are either manually intensive for multiple iterations or limited to testing only single-turn interactions. We present TeachTune, where teachers can create simulated students and review PCAs by observing automated chats between PCAs and simulated students. Our technical pipeline instructs an LLM-based student to simulate prescribed knowledge levels and traits, helping teachers explore diverse conversation patterns. Our pipeline could produce simulated students whose behaviors correlate highly to their input knowledge and motivation levels within 5\% and 10\% accuracy gaps. Thirty science teachers designed PCAs in a between-subjects study, and using TeachTune resulted in a lower task load and higher student profile coverage over a baseline.},
booktitle = {Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems},
articleno = {1073},
numpages = {28},
keywords = {LLM-assisted evaluation, Simulated students, Pedagogical conversational agents},
location = {Yokohama, Japan},
series = {CHI '25}
}
```

<a id="cite-10.1145/3706598.3713773"></a>

## 10.1145/3706598.3713773

```bibtex
@inproceedings{10.1145/3706598.3713773,
author = {Xu, Songlin and Wen, Hao-Ning and Pan, Hongyi and Dominguez, Dallas and Hu, Dongyin and Zhang, Xinyu},
title = {Classroom Simulacra: Building Contextual Student Generative Agents in Online Education for Learning Behavioral Simulation},
year = {2025},
isbn = {9798400713941},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3706598.3713773},
doi = {10.1145/3706598.3713773},
abstract = {Student simulation supports educators to improve teaching by interacting with virtual students. However, most existing approaches ignore the modulation effects of course materials because of two challenges: the lack of datasets with granularly annotated course materials, and the limitation of existing simulation models in processing extremely long textual data. To solve the challenges, we first run a 6-week education workshop from N = 60 students to collect fine-grained data using a custom built online education system, which logs students’ learning behaviors as they interact with lecture materials over time. Second, we propose a transferable iterative reflection (TIR) module that augments both prompting-based and finetuning-based large language models (LLMs) for simulating learning behaviors. Our comprehensive experiments show that TIR enables the LLMs to perform more accurate student simulation than classical deep learning models, even with limited demonstration data. Our TIR approach better captures the granular dynamism of learning performance and inter-student correlations in classrooms, paving the way towards a “digital twin” for online education.},
booktitle = {Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems},
articleno = {789},
numpages = {26},
keywords = {Student Simulation, Generative Agents, Classroom Digital Twin},
location = {Yokohama, Japan},
series = {CHI '25}
}
```

<a id="cite-duan-etal-2026-history"></a>

## duan-etal-2026-history

```bibtex
@inproceedings{duan-etal-2026-history,
    title = "Who Am {I}? History-Aware Profiles for Student Simulation in Tutoring Dialogues",
    author = "Duan, Zhangqi  and
      Huang, Shuyan  and
      Scarlatos, Alexander  and
      Lee, Jaewook  and
      Woodhead, Simon  and
      Lan, Andrew",
    editor = "Lee, Hung-Yi  and
      Dev, Sunipa  and
      Li, Junyi Jessy  and
      Elliott, Desmond",
    booktitle = "Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing",
    month = oct,
    year = "2026",
    address = "Budapest, Hungary",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.emnlp-main.415/",
    doi = "10.18653/2026.emnlp-main.415",
    pages = "9504--9521",
    ISBN = "979-8-89176-459-0"
}
```

<a id="cite-wu-etal-2025-embracing"></a>

## wu-etal-2025-embracing

```bibtex
@inproceedings{wu-etal-2025-embracing,
    title = "Embracing Imperfection: Simulating Students with Diverse Cognitive Levels Using {LLM}-based Agents",
    author = "Wu, Tao  and
      Chen, Jingyuan  and
      Lin, Wang  and
      Li, Mengze  and
      Zhu, Yumeng  and
      Li, Ang  and
      Kuang, Kun  and
      Wu, Fei",
    editor = "Che, Wanxiang  and
      Nabende, Joyce  and
      Shutova, Ekaterina  and
      Pilehvar, Mohammad Taher",
    booktitle = "Proceedings of the 63rd Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.acl-long.488/",
    doi = "10.18653/v1/2025.acl-long.488",
    pages = "9887--9908",
    ISBN = "979-8-89176-251-0"
}
```

<a id="cite-que-etal-2026-one"></a>

## que-etal-2026-one

```bibtex
@inproceedings{que-etal-2026-one,
    title = "One {LLM} Does Not Simulate All Students: Ability-Aware Student Simulation via Cognitive Diagnosis Guided {LLM} Assignment",
    author = "Que, Huixing  and
      Liu, Qi  and
      Gao, Weibo  and
      Huang, Zhenya",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {ACL} 2026",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.findings-acl.302/",
    doi = "10.18653/v1/2026.findings-acl.302",
    pages = "6067--6084",
    ISBN = "979-8-89176-395-1"
}
```

<a id="cite-jiang2026hachimiiiroleplaylearnerbehavior"></a>

## jiang2026hachimiiiroleplaylearnerbehavior

```bibtex
@misc{jiang2026hachimiiiroleplaylearnerbehavior,
      title={HACHIMI-II: From Role-Play to Learner Behavior Modeling for Faithful Student Simulation}, 
      author={Yilin Jiang and Fei Tan and Xuanyu Yin and Jing Leng and Aimin Zhou},
      year={2026},
      eprint={2610.19654},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2610.19654}, 
}
```

<a id="cite-chen-etal-2026-cpt"></a>

## chen-etal-2026-cpt

```bibtex
@inproceedings{chen-etal-2026-cpt,
    title = "{CPT}-Agent: A Cognitive Process Theory-driven Framework for Student Simulation in Writing Development",
    author = "Chen, Yuhan  and
      Shen, Zizhuo  and
      Cheng, Miaomiao  and
      Han, Xu  and
      Gong, Jiefu  and
      Wang, Shijin  and
      Song, Wei",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.846/",
    doi = "10.18653/v1/2026.acl-long.846",
    pages = "18596--18616",
    ISBN = "979-8-89176-390-6"
}
```

<a id="cite-Nguyen2026"></a>

## Nguyen2026

```bibtex
@Article{Nguyen2026,
author="Nguyen, Ha
and Cao, Jie",
title="Exploring the Capacity of Large Language Models to Simulate Students’ Scientific Thinking: Insights for Responsive Teaching",
journal="Journal of Science Education and Technology",
year="2026",
month="May",
day="21",
abstract="The success of responsive science teaching to elicit, foreground, and pursue the substance of students’ ideas depends on how teachers can recognize and respond to these ideas and connect them to disciplinary perspectives. One approach to supporting responsive teaching is to design instruction that facilitates students’ scientific sensemaking and invites teachers to consider possible student ideas. Generating students’ ideas, however, is labor-intensive as it requires understanding of learning content and instructional contexts. In this work, we explore the capacity of several large language models (LLMs), including OpenAI’s GPT-5-mini, GPT-4o, Claude’s Sonnet 4, Gemini 2.5 Flash, Mistral 7B, and Llama-4-17B, to simulate 8820 students’ ideas in science learning activities across domains (life sciences, physics, and chemistry) and grade levels (elementary, middle, and high school) to support instruction planning. Findings indicate that the LLM-simulated responses are realistic and are mostly at the target grade levels for knowledge scope and readability. We observe variations in performance across LLMs and grade levels, with LLMs producing more within-scope ideas for high school lessons and overly complex ideas for lower grades. Interviews with six teachers using the LLM-generated ideas with their own lesson plans reveal that the simulated student responses are overall realistic and align with the lessons’ objectives. Responses are most useful when they spark teachers’ sensemaking about what students know and suggest relevant instructional scaffolds. We discuss how to improve LLMs’ simulations of student thinking and promote responsive science teaching with AI-generated insights.",
issn="1573-1839",
doi="10.1007/s10956-026-10333-5",
url="https://doi.org/10.1007/s10956-026-10333-5",
}
```

<a id="cite-Yu2026"></a>

## Yu2026

```bibtex
@Article{Yu2026,
author="Yu, Ji-Fan
and Zhang-Li, Daniel
and Zhang, Zhe-Yuan
and Wang, Yu-Cheng
and Li, Hao-Xuan
and Lim, Joy Jia Yin
and Hao, Zhan-Xin
and Tu, Shang-Qing
and Zhang, Lu
and Dai, Xu-Sheng
and Jiang, Jian-Xiao
and Yang, Shen
and Qin, Fei
and Li, Ze-Kun
and Liu, Bing-Lin
and Cong, Xin
and Xu, Bin
and Hou, Lei
and Li, Man-Li
and Li, Juan-Zi
and Liu, Hui-Qin
and Zhang, Yu
and Liu, Zhi-Yuan
and Sun, Mao-Song",
title="From MOOC to MAIC: Reimagine Online Teaching and Learning Through LLM-Driven Agents",
journal="Journal of Computer Science and Technology",
year="2026",
month="Jan",
day="01",
volume="41",
number="1",
pages="394--414",
abstract="Since the first instances of online education, where courses were uploaded to accessible and shared online platforms, this form of scaling the dissemination of human knowledge to reach a broader audience has sparked extensive discussion and widespread adoption. Since personalized learning still holds significant potential for improvement, new artificial intelligence (AI) technologies have been continuously integrated into this learning format, resulting in a variety of educational AI applications such as educational recommendation and intelligent tutoring. The emergence of intelligence in large language models (LLMs) has allowed these educational enhancements to be built upon a unified foundational model, enabling deeper integration. In this context, we propose MAIC (Massive AI-Empowered Course), a new form of online education that leverages LLM-driven multi-agent systems to construct an AI-augmented classroom, balancing scalability with adaptivity. Beyond exploring the conceptual framework and technical innovations, we conduct preliminary experiments at Tsinghua University, Beijing, one of the leading universities in China. Drawing from more than 100 000 learning records of more than 500 students, we obtain a series of valuable observations and initial analyses. This project will continue to evolve, ultimately aiming to establish a comprehensive open platform that supports and unifies research, technology, and applications to explore the possibilities of online education in the era of large-model AI. We envision this platform as a collaborative hub that brings together educators, researchers, and innovators to collectively explore the future of AI-driven online education.",
issn="1860-4749",
doi="10.1007/s11390-025-6000-0",
url="https://doi.org/10.1007/s11390-025-6000-0",
}
```

<a id="cite-Tran_Dang_Nguyen_2026"></a>

## Tran_Dang_Nguyen_2026

```bibtex
@article{Tran_Dang_Nguyen_2026, title={SAGE: A Compositional Multi-Agent LLM Framework with Pedagogical Reasoning for Structured Collaborative Problem Solving}, volume={40}, url={https://ojs.aaai.org/index.php/AAAI/article/view/42120}, DOI={10.1609/aaai.v40i48.42120}, abstractNote={While AI can simulate virtual classrooms, effective collaborative learning requires both dynamic interaction and a well-structured pedagogical plan. To address this, we introduce SAGE (Scaffolded Agent-Guided Education), a novel, compositional two-phase framework. First, a planning module automatically generates an optimized pedagogical scenario using a dedicated team of agents. Second, this scenario is used to configure a conversation module, where autonomous agents engage a student in a structured, real-time dialogue. This approach ensures that dynamic, multi-agent interactions are grounded in a pedagogically sound foundation. We evaluate SAGE through simulation and a study with real students. Results show improved performance against a next-speaker prediction baseline (achieving a 72.13% win rate) and demonstrate effective group dynamics. Specifically, our study with students reveals high role adherence from AI agents, a balanced progression between task-oriented and socio-emotional interactions, and a clear scaffolding effect where instructional support fades as learner autonomy increases. Our findings highlight the significant potential of synergizing automated instructional design with autonomous conversational execution for collaborative learning.}, number={48}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Tran, Van-Khanh and Dang, Van-Khai and Nguyen, Duc-Huy}, year={2026}, month={Mar.}, pages={40872–40879} }
```

<a id="cite-solera-monforte-etal-2024-mate-simulating"></a>

## solera-monforte-etal-2024-mate-simulating

```bibtex
@inproceedings{solera-monforte-etal-2024-mate-simulating,
    title = "Be My Mate: Simulating Virtual Students for collaboration using Large Language Models",
    author = "Solera-Monforte, Sergi  and
      Arnau-Gonz{\'a}lez, Pablo  and
      Arevalillo-Herr{\'a}ez, Miguel",
    editor = "Mahamood, Saad  and
      Minh, Nguyen Le  and
      Ippolito, Daphne",
    booktitle = "Proceedings of the 17th International Natural Language Generation Conference: System Demonstrations",
    month = sep,
    year = "2024",
    address = "Tokyo, Japan",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2024.inlg-demos.1/",
    doi = "10.18653/v1/2024.inlg-demos.1",
    pages = "1--3"
}
```

<a id="cite-arana-etal-2025-foundations"></a>

## arana-etal-2025-foundations

```bibtex
@inproceedings{arana-etal-2025-foundations,
    title = "Foundations of {PEERS}: Assessing {LLM} Role Performance in Educational Simulations",
    author = "Arana, Jasper Meynard  and
      Carandang, Kristine Ann M.  and
      Casin, Ethan Robert  and
      Alis, Christian  and
      Tan, Daniel Stanley  and
      Legara, Erika Fille  and
      Monterola, Christopher",
    editor = "Zhao, Jin  and
      Wang, Mingyang  and
      Liu, Zhu",
    booktitle = "Proceedings of the 63rd Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 4: Student Research Workshop)",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.acl-srw.66/",
    doi = "10.18653/v1/2025.acl-srw.66",
    pages = "908--918",
    ISBN = "979-8-89176-254-1"
}
```

<a id="cite-HAO2026105472"></a>

## HAO2026105472

```bibtex
@article{HAO2026105472,
title = {Mapping student-AI interaction dynamics in multi-agent learning environments: Supporting personalized learning and reducing performance gaps},
journal = {Computers \& Education},
volume = {241},
pages = {105472},
year = {2026},
issn = {0360-1315},
doi = {https://doi.org/10.1016/j.compedu.2025.105472},
url = {https://www.sciencedirect.com/science/article/pii/S0360131525002404},
author = {Zhanxin Hao and Jie Cao and Ruimiao Li and Jifan Yu and Zhiyuan Liu and Yu Zhang},
keywords = {Multi-agent system, Learning engagement, Distance education and online learning, Human-computer interface, Lag sequential analysis},
abstract = {Multi-agent AI systems, which simulate diverse instructional roles such as teachers and peers, offer new possibilities for personalized and interactive learning. Yet, the specific patterns of student-AI interaction and their pedagogical implications remain unclear. This study explores how university students engaged with multiple AI agents during a six-module course, and how these interactions influenced cognitive outcomes (learning gains) and non-cognitive factors (motivation, technology acceptance). Through the analysis of dialogue data, two core engagement patterns were identified: co-construction of knowledge and co-regulation. Students with lower prior knowledge relied more on co-construction of knowledge sequences and showed higher learning gains and post-course motivation. In contrast, students with higher prior knowledge engaged more in co-regulation behaviors but demonstrated limited learning improvement. Technology acceptance increased across all groups. These findings suggest that multi-agent systems can effectively support differentiated engagement and help reduce performance gaps by adapting to students' varying needs. This study makes three innovative contributions to existing research: it is based on a long-term formal curriculum, moving beyond fragmented, short-term interactions; it investigates a multi-agent collaborative mechanism that simulates diverse pedagogical roles (e.g., AI teacher, AI teaching assistance, AI classmates), distinguishing this work from single-agent systems; and it explores differentiated interaction modes based on prior knowledge, providing critical teaching implications for personalized learning.}
}
```

<a id="cite-PENTANGELO2025102278"></a>

## PENTANGELO2025102278

```bibtex
@article{PENTANGELO2025102278,
title = {SENEM-AI: Leveraging LLMs for student behavior simulation in virtual learning environments},
journal = {SoftwareX},
volume = {31},
pages = {102278},
year = {2025},
issn = {2352-7110},
doi = {https://doi.org/10.1016/j.softx.2025.102278},
url = {https://www.sciencedirect.com/science/article/pii/S2352711025002456},
author = {Viviana Pentangelo and Luigi Turco and Stefano Lambiase and Carmine Gravino and Fabio Palomba},
keywords = {Virtual learning environment, Students simulation, Teacher training, LLM agents},
abstract = {SENEM-AI is a 3D virtual environment-based tool designed to enhance teaching and presentation skills by leveraging immersive simulations. Built upon the SENEM platform, it integrates virtual students powered by LLaMA with distinct personalities that simulate realistic classroom interactions. Educators can refine their communication strategies by reacting to dynamically generated questions. Preliminary evaluations highlighted its usability and potential impact, with participants valuing the immersive experience and engagement. SENEM-AI represents a novel approach to supporting educators through accessible technology, paving the way for further research into AI-driven teaching aids and training environments in virtual settings. Tool video: https://www.youtube.com/watch?v=uHg25Gooi58}
}
```

<a id="cite-11568604"></a>

## 11568604

```bibtex
@INPROCEEDINGS{11568604,
  author={Memari, Majid and Ruggles, Krista},
  booktitle={2026 Intermountain Engineering, Technology and Computing (IETC)}, 
  title={AI-ClassSims: Multi-Agent LLM Classroom Simulation with Real-Time Feedback for Teacher Training}, 
  year={2026},
  volume={},
  number={},
  pages={1-5},
  keywords={Aging;Feedback;Pediatrics;Artificial intelligence;Modeling;Testing;Simulation;Large language models;Current;Memory;AI in education;classroom simulation;teacher training;large language models;multi-agent systems;real-time feedback;elementary education},
  doi={10.1109/IETC69527.2026.11568604}}
```

<a id="cite-doi:10.1177/07356331261494349"></a>

## doi:10.1177/07356331261494349

```bibtex
@article{doi:10.1177/07356331261494349,
author = {Ruiqing Du and Zengzhao Chen and Yawen Shi and Chengliang Wang and Haiming Zhao and Zhifeng Wang},
title ={From Prompting to Scaffolding: Divergent Human–AI Interaction Pathways of Pre-Service Teachers in Multi-Agent Micro-Teaching Simulation (MAMS)},

journal = {Journal of Educational Computing Research},
volume = {0},
number = {0},
pages = {07356331261494349},
year = {2026},
doi = {10.1177/07356331261494349},

URL = { 
    
        https://doi.org/10.1177/07356331261494349
    
    

},
eprint = { 
    
        https://doi.org/10.1177/07356331261494349
    
    

}
,
    abstract = { Traditional micro-teaching offers limited opportunities for pre-service teachers to rehearse classroom contingencies in repeatable, standardized ways. This study developed a multi-agent micro-teaching simulation (MAMS), informed by professional noticing, to expand practice-based learning opportunities for pre-service mathematics teachers (PSTs). MAMS integrates differentiated virtual students, standardized challenge events, and Dean Agent prompts to create comparable classroom contingencies. Sixty-four PSTs completed two simulated micro-teaching sessions and were analytically classified into higher and lower baseline mathematics pedagogical content knowledge (MPCK) profiles. Outcomes included teacher self-efficacy, MPCK performance, and Community of Inquiry presence; interaction logs were analyzed using event-anchored lag sequential analysis. Under the standardized MAMS condition, outcome analyses showed observed pre–post changes and modest baseline-adjusted profile differences. The higher baseline MPCK profile showed stronger MPCK response-strategy performance and higher Teaching Presence; Social and Cognitive Presence showed no reliable profile differences. Log analyses revealed divergent feedback-to-action pathways: higher baseline MPCK PSTs more often moved from Dean Agent prompts to diagnostic questioning and scaffolding, followed by substantive student responses, whereas lower baseline MPCK PSTs more often shifted to direct instruction or process regulation, followed by continued low participation. These findings suggest a need for prior-knowledge-responsive scaffolding in AI-supported teacher education. }
}
```

<a id="cite-DAI2026102381"></a>

## DAI2026102381

```bibtex
@article{DAI2026102381,
title = {Investigating preservice teachers’ emotions and dialogic teaching practices in simulation-based learning with artificial intelligence-powered virtual student agents},
journal = {Learning and Instruction},
volume = {104},
pages = {102381},
year = {2026},
issn = {0959-4752},
doi = {https://doi.org/10.1016/j.learninstruc.2026.102381},
url = {https://www.sciencedirect.com/science/article/pii/S0959475226000666},
author = {Chih-Pu Dai and Fengfeng Ke and Nuodi Zhang and Alex Barrett and Luke West and Saptarshi Bhowmik and Sherry A. Southerland and Xin Yuan},
keywords = {Artificial intelligence, Teacher education, Virtual agents, Virtual reality},
abstract = {Structured Abstract
Background
Preparing preservice teachers to foster students' critical thinking through productive and constructive teaching practices is a central goal in teacher education, yet difficult to accomplish in clinical settings. Virtual reality (VR) simulations, featuring artificial intelligence (AI)-powered student agents, offer a promising avenue for developing and rehearsing core teaching skills. Despite this potential, limited research has explored preservice teachers’ emotional experiences, and their development of dialogic teacher talk in such simulations.
Aims
This study investigated emotions and dialogic teaching practices of preservice teachers as they engaged with AI-powered virtual students in a VR-supported teaching simulation.
Sample
Twenty-two preservice teachers from teacher preparation programs participated in the study.
Methods
An explanatory sequential mixed-methods design was employed. Quantitative data were analyzed using data mining and heuristic evaluation techniques, followed by qualitative analysis to interpret emotions and patterns of dialogic teaching practices.
Results
The findings suggested that preservice teachers' feelings of “frustration and anger,” accompanied by “satisfaction” (i.e., when observing AI-powered “students” improve and make progress), contributed to positive emotions such as “joy.” The findings also support the critical idea that the dialogic teacher talk enacted in the teaching simulation allowed for many of the activities seen in real word discussions, including probing students’ ideas, building on those ideas, and moving toward consensus in group knowledge construction.
Conclusions
VR teaching simulations with AI-powered students can elicit authentic emotions and foster meaningful dialogic teaching practices among preservice teachers. These tools show promise as a complement to traditional field experiences in teacher education.}
}
```

<a id="cite-shi-etal-2025-educationq"></a>

## shi-etal-2025-educationq

```bibtex
@inproceedings{shi-etal-2025-educationq,
    title = "{E}ducation{Q}: Evaluating {LLM}s' Teaching Capabilities Through Multi-Agent Dialogue Framework",
    author = "Shi, Yao  and
      Liang, Rongkeng  and
      Xu, Yong",
    editor = "Che, Wanxiang  and
      Nabende, Joyce  and
      Shutova, Ekaterina  and
      Pilehvar, Mohammad Taher",
    booktitle = "Proceedings of the 63rd Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.acl-long.1576/",
    doi = "10.18653/v1/2025.acl-long.1576",
    pages = "32799--32828",
    ISBN = "979-8-89176-251-0"
}
```

<a id="cite-dinucu-jianu-etal-2025-problem"></a>

## dinucu-jianu-etal-2025-problem

```bibtex
@inproceedings{dinucu-jianu-etal-2025-problem,
    title = "From Problem-Solving to Teaching Problem-Solving: Aligning {LLM}s with Pedagogy using Reinforcement Learning",
    author = "Dinucu-Jianu, David  and
      Macina, Jakub  and
      Daheim, Nico  and
      Hakimi, Ido  and
      Gurevych, Iryna  and
      Sachan, Mrinmaya",
    editor = "Christodoulopoulos, Christos  and
      Chakraborty, Tanmoy  and
      Rose, Carolyn  and
      Peng, Violet",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-main.15/",
    doi = "10.18653/v1/2025.emnlp-main.15",
    pages = "272--292",
    ISBN = "979-8-89176-332-6"
}
```

<a id="cite-KADAM2026103316"></a>

## KADAM2026103316

```bibtex
@article{KADAM2026103316,
title = {A simulation framework for benchmarking reinforcement learning policies in adaptive mock-interview tutoring},
journal = {Simulation Modelling Practice and Theory},
volume = {151},
pages = {103316},
year = {2026},
issn = {1569-190X},
doi = {https://doi.org/10.1016/j.simpat.2026.103316},
url = {https://www.sciencedirect.com/science/article/pii/S1569190X26000651},
author = {Shilpa Kadam and Snehanshu Banerjee and Jabez Christopher and P.T.V. Praveen Kumar and Dipak Kumar Satpathi},
keywords = {Simulation modelling, Reinforcement learning, Markov decision processes, Sequential decision making, Student simulation, Adaptive tutoring systems},
abstract = {Adaptive tutoring systems require sequential decision policies that balance assessment and remediation under limited interaction budgets. Evaluating such policies directly with real learners is difficult due to ethical constraints, limited data, and potential negative learning outcomes. Simulation environments therefore provide a controlled and reproducible setting for studying alternative instructional strategies before real-world deployment. This paper presents a simulation framework for benchmarking question–content sequencing policies in adaptive mock-interview tutoring systems. The simulator models learner knowledge evolution across multiple learning outcomes using an Item Response Theory-based response model together with simulated remediation effects from heterogeneous learning resources. The tutoring process is formulated as a finite-horizon Markov decision process where actions jointly determine question difficulty, learning outcome, and remediation modality. The novelty of the work lies in the integrated benchmarking setup rather than in proposing a new generic reinforcement learning algorithm: the framework combines mock-interview tutoring, question-content sequencing, factorized tutoring actions, curriculum blueprint constraints, and multi-metric policy evaluation in a single reproducible simulation environment. Using this environment, we evaluate several policy classes including rule-based heuristics, model-free reinforcement learning methods (DQN, PPO), and model-based approaches (PETS, MBPO). Experimental results with simulated learners highlight differences in learning efficiency, policy stability, and time-to-mastery. The proposed simulator provides a reproducible benchmark for evaluating sequential tutoring policies prior to deployment in real educational systems.}
}
```

<a id="cite-wang-etal-2025-training"></a>

## wang-etal-2025-training

```bibtex
@inproceedings{wang-etal-2025-training,
    title = "Training Turn-by-Turn Verifiers for Dialogue Tutoring Agents: The Curious Case of {LLM}s as Your Coding Tutors",
    author = "Wang, Jian  and
      Dai, Yinpei  and
      Zhang, Yichi  and
      Ma, Ziqiao  and
      Li, Wenjie  and
      Chai, Joyce",
    editor = "Che, Wanxiang  and
      Nabende, Joyce  and
      Shutova, Ekaterina  and
      Pilehvar, Mohammad Taher",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {ACL} 2025",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.findings-acl.642/",
    doi = "10.18653/v1/2025.findings-acl.642",
    pages = "12416--12436",
    ISBN = "979-8-89176-256-5"
}
```

<a id="cite-macina-etal-2025-mathtutorbench"></a>

## macina-etal-2025-mathtutorbench

```bibtex
@inproceedings{macina-etal-2025-mathtutorbench,
    title = "{M}ath{T}utor{B}ench: A Benchmark for Measuring Open-ended Pedagogical Capabilities of {LLM} Tutors",
    author = "Macina, Jakub  and
      Daheim, Nico  and
      Hakimi, Ido  and
      Kapur, Manu  and
      Gurevych, Iryna  and
      Sachan, Mrinmaya",
    editor = "Christodoulopoulos, Christos  and
      Chakraborty, Tanmoy  and
      Rose, Carolyn  and
      Peng, Violet",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.emnlp-main.11/",
    doi = "10.18653/v1/2025.emnlp-main.11",
    pages = "204--221",
    ISBN = "979-8-89176-332-6"
}
```

<a id="cite-10.1145/3774398.3811608"></a>

## 10.1145/3774398.3811608

```bibtex
@inproceedings{10.1145/3774398.3811608,
author = {Ion, Michael and Collins-Thompson, Kevyn},
title = {Measuring Simulation Fidelity via Statistical Detectability: A Diagnostic Framework for AI-Generated Tutoring Conversations},
year = {2026},
isbn = {9798400722936},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3774398.3811608},
doi = {10.1145/3774398.3811608},
abstract = {Large-scale, realistic simulations of learning interactions powered by large language models (LLMs) have the potential for significant impact in educational research and practice at scale: from allowing fast, inexpensive, safe evaluation, and pretesting of AIassisted systems, to scalable practice sessions in teacher preparation programs. However, if synthetic conversations do not preserve essential statistical properties of real interactions – especially those related to cognitive aspects of teaching and learning – conclusions drawn from them may fail to generalize to authentic settings. Basic methods to estimate the fidelity of synthetic data, such as nonparametric tests of distributional similarity or comparing marginal distributions for individual features, lack detailed diagnostic ability and interpretability, especially when real data are characterized by complex feature interactions.We propose measuring synthetic conversation quality in terms of interpretable statistical detectability, using as a starting point recent progress in statistics developing the propensity score mean squared error (pMSE) ratio metric, originally introduced for synthetic tabular data validation. We show how to adapt the pMSE approach to conversation data by first developing a feature extraction workflow that maps variable-length natural language dialogues to a rich representation vector capturing both surface patterns (message length, vocabulary, turn structure) and cognitive dynamics (confusion duration, resolution patterns, hint sensitivity).By sampling from a reference dataset of authentic online tutoring dialogues, we create and evaluate a series of increasingly sophisticated synthetic conversational datasets generated by iteratively improved prompt strategies with a state-of-the-art LLM. We show that our fidelity assessment framework is effective at detecting real vs synthetic differences not only between marginal distributions of surface features (e.g., mean and variance of tutor message lengths), but also joint distributions of cognitive-related features (e.g., confusion rate {\texttimes} confusion duration). These pMSE-based measures also effectively replicate the sophistication levels of our prompt strategies. However, even the most advanced prompt strategy (V4) produces a normalized pMSE of 50.6\% (lower is better, zero is ideal), showing that substantial potential for improvement still exists for LLM-based generation of synthetic tutoring conversations.},
booktitle = {Proceedings of the Thirteenth ACM Conference on Learning @ Scale},
pages = {114–124},
numpages = {11},
keywords = {synthetic data validation, large language models, educational simulation, propensity score methods, fidelity measurement},
location = {Seoul, Republic of Korea},
series = {L@S '26}
}
```

<a id="cite-10.58459/icce.2025.6066"></a>

## 10.58459/icce.2025.6066

```bibtex
@article{10.58459/icce.2025.6066, title={How Real Is {AI} Tutoring? {Comparing} Simulated and Human Dialogues in One-on-One Instruction}, author={Li, Ruijia and Jiang, Yuan-Hao and Wang, Jiatong and Jiang, Bo}, url={https://library.apsce.net/index.php/ICCE/article/view/6066}, DOI={10.58459/icce.2025.6066}, abstractNote={Heuristic and scaffolded teacher-student dialogues are widely regarded as critical for fostering students’ higher-order thinking and deep learning. However, large language models (LLMs) currently face challenges in generating pedagogically rich interactions. This study systematically investigates the structural and behavioral differences between AI-simulated and authentic human tutoring dialogues. We conducted a quantitative comparison using an Initiation-Response-Feedback (IRF) coding scheme and Epistemic Network Analysis (ENA). The results show that human dialogues are significantly superior to their AI counterparts in utterance length, as well as in questioning (I-Q) and general feedback (F-F) behaviors. More importantly, ENA results reveal a fundamental divergence in interactional patterns: human dialogues are more cognitively guided and diverse, centered around a "question-factual response-feedback" teaching loop that clearly reflects pedagogical guidance and student-driven thinking; in contrast, simulated dialogues exhibit a pattern of structural simplification and behavioral convergence, revolving around an "explanation-simplistic response" loop that is essentially a simple information transfer between the teacher and student. These findings illuminate key limitations in current AI-generated tutoring and provide empirical guidance for designing and evaluating more pedagogically effective generative educational dialogue systems.}, journal={International Conference on Computers in Education}, year={2025}, month={Dec.} }
```

<a id="cite-vu-etal-2025-bayesian"></a>

## vu-etal-2025-bayesian

```bibtex
@inproceedings{vu-etal-2025-bayesian,
    title = "A {B}ayesian Approach to Inferring Prerequisite Structures and Topic Difficulty in Language Learning",
    author = "Vu, Anh-Duc  and
      Hou, Jue  and
      Katinskaia, Anisia  and
      Sheu, Ching-Fan  and
      Yangarber, Roman",
    editor = {Kochmar, Ekaterina  and
      Alhafni, Bashar  and
      Bexte, Marie  and
      Burstein, Jill  and
      Horbach, Andrea  and
      Laarmann-Quante, Ronja  and
      Tack, Ana{\"i}s  and
      Yaneva, Victoria  and
      Yuan, Zheng},
    booktitle = "Proceedings of the 20th Workshop on Innovative Use of {NLP} for Building Educational Applications ({BEA} 2025)",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.bea-1.53/",
    doi = "10.18653/v1/2025.bea-1.53",
    pages = "737--751",
    ISBN = "979-8-89176-270-1"
}
```

<a id="cite-10966044"></a>

## 10966044

```bibtex
@ARTICLE{10966044,
  author={Zhang, Xueqiao and Zhang, Chao and Sun, Jianwen and Xiao, Jun and Yang, Yi and Luo, Yawei},
  journal={IEEE Transactions on Learning Technologies}, 
  title={EduPlanner: LLM-Based Multiagent Systems for Customized and Intelligent Instructional Design}, 
  year={2025},
  volume={18},
  number={},
  pages={416-427},
  keywords={Education;Mathematics;Optimization;Mathematical models;Collaboration;Artificial intelligence;Multi-agent systems;Educational technology;Training;Sugar;Instructional design;intelligent agent;large language models (LLMs);multiple agents;smart education},
  doi={10.1109/TLT.2025.3561332}}
```

<a id="cite-10.1145/3774904.3792245"></a>

## 10.1145/3774904.3792245

```bibtex
@inproceedings{10.1145/3774904.3792245,
author = {Lim, Joy Jia Yin and He, Ye and Yu, Jifan and Cong, Xin and Zhang-Li, Daniel and Liu, Zhiyuan and Liu, Huiqin and Hou, Lei and Li, Juanzi and Xu, Bin},
title = {Personalized Learning Path Planning through Goal-Driven Learner State Modeling},
year = {2026},
isbn = {9798400723070},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3774904.3792245},
doi = {10.1145/3774904.3792245},
abstract = {Personalized Learning Path Planning (PLPP) aims to design adaptive learning paths that align with individual goals. While large language models (LLMs) show potential in personalizing learning experiences, existing approaches often lack mechanisms for goal-aligned planning. We introduce Pxplore, a novel framework for PLPP that integrates a reinforcement-based training paradigm and an LLM-driven educational architecture. We design a structured learner state model and an automated reward function that transforms abstract objectives into computable signals. We train the policy combining supervised fine-tuning (SFT) and Group Relative Policy Optimization (GRPO), and deploy it within a real-world learning platform. Extensive experiments validate Pxplore's effectiveness in producing coherent, personalized, and goal-driven learning paths. We release our code and dataset at https://github.com/Pxplore/pxplore-algo.},
booktitle = {Proceedings of the ACM Web Conference 2026},
pages = {6067–6078},
numpages = {12},
keywords = {personalized learning path planning, learner state modeling, reinforcement learning, group relative policy optimization},
location = {Dubai, United Arab Emirates},
series = {WWW '26}
}
```

<a id="cite-sheng-etal-2026-learnercompass"></a>

## sheng-etal-2026-learnercompass

```bibtex
@inproceedings{sheng-etal-2026-learnercompass,
    title = "{L}earner{C}o{MPASS}: Intelligent Tutoring System with Dynamic Cognitive Diagnosis and Multi-Model Path Planning",
    author = "Sheng, Ziji  and
      Tie, Guiyao  and
      Wang, Weidong  and
      Zhou, Pan  and
      Liu, Daizong",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.408/",
    doi = "10.18653/v1/2026.acl-long.408",
    pages = "9016--9042",
    ISBN = "979-8-89176-390-6"
}
```

<a id="cite-Goslen2025"></a>

## Goslen2025

```bibtex
@Article{Goslen2025,
author="Goslen, Alex
and Kim, Yeo Jin
and Rowe, Jonathan
and Lester, James",
title="LLM-Based Student Plan Generation for Adaptive Scaffolding in Game-Based Learning Environments",
journal="International Journal of Artificial Intelligence in Education",
year="2025",
month="Jun",
day="01",
volume="35",
number="2",
pages="533--558",
abstract="The development of large language models offers new possibilities for enhancing adaptive scaffolding of student learning in game-based learning environments. In this work, we present a novel framework for automatic plan generation that utilizes text-based representations of students’ actions within a game-based learning environment, Crystal Island, to inform adaptive scaffolding of student goal setting and planning, which are critical elements of self-regulated learning. Plan generation is the task of automatically generating a set of low-level actions that contribute toward accomplishing a target goal given a sequence of student gameplay and their prior completed goals. We investigate the use of two pre-trained large language models, T5 and GPT-3.5, in the plan generation framework. The models utilize 144 middle school students gameplay data, encompassing a total of 11,610 event sequences, as input. The plans generated by the model are subsequently evaluated against plans crafted by students during gameplay utilizing an in-game planning support tool in Crystal Island. We compare automatically generated plans to students’ manually generated in terms of the number of matching low-level actions, the number of actions that match when mapped to higher-level categories of actions, and the distribution of categories of actions within plans. Results indicate that automatically generated plans from both models largely align in terms of the high-level categories of actions that are included, but the generated plans feature fewer low-level actions than students’ plans. Plans generated by T5 align more closely with student plans, whereas GPT-3.5, though not following student planning patterns, produces valid plans as well. These findings suggest that LLMs show significant promise for automatically generating plans that can be used to devise run-time adaptive scaffolding for student planning in game-based learning environments.",
issn="1560-4306",
doi="10.1007/s40593-024-00421-1",
url="https://doi.org/10.1007/s40593-024-00421-1"
}
```

<a id="cite-arana-etal-2026-pathbuilder"></a>

## arana-etal-2026-pathbuilder

```bibtex
@inproceedings{arana-etal-2026-pathbuilder,
    title = "{P}ath{B}uilder: A Quality-Controlled {LLM} System for Personalized Learning Pathways",
    author = "Arana, Jasper Meynard  and
      Ma{\~n}acop, John Andrew  and
      Manacop, John Allen  and
      Garcia, Roy Andrew  and
      Piniera, Keith Rick  and
      Carandang, Kristine Ann M.  and
      Casin, Ethan Robert  and
      Alis, Christian  and
      Monterola, Christopher",
    editor = "Durrett, Greg  and
      Jian, Ping",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 3: System Demonstrations)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-demo.50/",
    doi = "10.18653/v1/2026.acl-demo.50",
    pages = "504--514",
    ISBN = "979-8-89176-392-0"
}
```

<a id="cite-liu-etal-2026-personapath"></a>

## liu-etal-2026-personapath

```bibtex
@inproceedings{liu-etal-2026-personapath,
    title = "{P}ersona{P}ath: Towards Knowledge-Centric Personalized Learning Path Planning",
    author = "Liu, Yu  and
      Liu, Zeming  and
      Zhang, Tianle  and
      Cheng, Zihao  and
      Guo, Yuhang  and
      Chen, Kehai  and
      Zhang, Min  and
      Wang, Yunhong  and
      Wang, Haifeng",
    editor = "Zhang, Yue  and
      Xu, Ruifeng  and
      Purwarianti, Ayu  and
      Rong, Tong  and
      Suzuki, Jun",
    booktitle = "Proceedings of the 15th International Joint Conference on Natural Language Processing and the 5th Conference of the {A}sia-Pacific Chapter of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = nov,
    year = "2026",
    address = "Hengqin, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.aacl-long.154/",
    doi = "10.18653/2026.aacl-long.154",
    pages = "3387--3423",
    ISBN = "979-8-89176-439-2"
}
```

<a id="cite-Zhou2022"></a>

## Zhou2022

```bibtex
@Article{Zhou2022,
author="Zhou, Guojing
and Azizsoltani, Hamoon
and Ausin, Markel Sanz
and Barnes, Tiffany
and Chi, Min",
title="Leveraging Granularity: Hierarchical Reinforcement Learning for Pedagogical Policy Induction",
journal="International Journal of Artificial Intelligence in Education",
year="2022",
month="Jun",
day="01",
volume="32",
number="2",
pages="454--500",
abstract="In interactive e-learning environments such as Intelligent Tutoring Systems, pedagogical decisions can be made at different levels of granularity. In this work, we focus on making decisions at two levels: whole problems vs. single steps and explore three types of granularity: problem-level only (Prob-Only), step-level only (Step-Only) and both problem and step levels (Both). More specifically, for Prob-Only, our pedagogical agency decides whether the next problem should be a worked example (WE) or a problem-solving (PS). In WEs, students observe how the tutor solves a problem while in PSs students solve the problem themselves. For Step-Only, the agent decides whether to elicit the student’s next solution step or to tell the step directly. Here the student and the tutor co-construct the solution and we refer to this type of task as collaborative problem-solving (CPS). For Both, the agency first decides whether the next problem should be a WE, a PS, or a CPS and based on the problem-level decision, the agent then makes step-level decisions on whether to elicit or tell each step. In a series of classroom studies, we compare the three types of granularity under random yet reasonable pedagogical decisions. Results showed that while Prob-Only may be less effective for High students, Step-Only may be less effective for Low ones, Both can be effective for both High and Low students. Motivated by these findings, we propose and apply an offline, off-policy Gaussian Processes based Hierarchical Reinforcement Learning (HRL) framework to induce a hierarchical pedagogical policy that makes adaptive, effective decisions at both the problem and step levels. In an empirical classroom study, our results showed that the HRL policy is significantly more effective than a Deep Q-Network (DQN) induced step-level policy and a random yet reasonable step-level baseline policy.",
issn="1560-4306",
doi="10.1007/s40593-021-00269-9",
url="https://doi.org/10.1007/s40593-021-00269-9"
}
```

<a id="cite-2024.EDM-long-papers.21"></a>

## 2024.EDM-long-papers.21

```bibtex
@inproceedings{2024.EDM-long-papers.21,
 abstract = {Reducing learning time or training time in intelligent tutors is a challenging research problem. In this study, we aim to reduce training time while maintaining student performance in intelligent tutors. We propose a Deep Reinforcement Learning (DRL) based method to determine when students need more training and when they don申ft. We design an adaptive pedagogical policy using the DRL method to reduce training time in intelligent tutors. We incorporate the pedagogical policy within an intelligent logic tutor. Based on the DRL method outcome, the pedagogical policy determines when to provide more training problems to students, and when training problems can be skipped. We conduct a study to examine the effectiveness of the proposed policy against a control without any adaptive interventions. We also evaluate the proposed policy against a comparison condition that provides training problems or worked examples during training based on a DRL policy, and a non-adaptive condition that also may provide or skip training problems for students. Our analysis provides empirical evidence that the proposed policy reduced training time compared to the control condition. Results show that the proposed policy is more effective compared to the comparison conditions in reducing training time and at the same time, maintaining student performance. Overall, the study demonstrates the efficacy of the proposed pedagogical policy.},
 address = {Atlanta, Georgia, USA},
 author = {Nazia Alam and Behrooz Mostafavi and Sutapa Dey Tithi and Min Chi and Tiffany Barnes},
 booktitle = {Proceedings of the 17th International Conference on Educational Data Mining},
 doi = {10.5281/zenodo.12729806},
 editor = {Benjamin Paaßen and Carrie Demmans Epp},
 isbn = {978-1-7336736-5-5},
 month = {July},
 pages = {251--261},
 publisher = {International Educational Data Mining Society},
 title = {How Much Training is Needed? Reducing Training Time using Deep Reinforcement Learning in an Intelligent Tutor},
 year = {2024}
}
```

<a id="cite-YUN2024111242"></a>

## YUN2024111242

```bibtex
@article{YUN2024111242,
title = {Doubly constrained offline reinforcement learning for learning path recommendation},
journal = {Knowledge-Based Systems},
volume = {284},
pages = {111242},
year = {2024},
issn = {0950-7051},
doi = {https://doi.org/10.1016/j.knosys.2023.111242},
url = {https://www.sciencedirect.com/science/article/pii/S0950705123009917},
author = {Yue Yun and Huan Dai and Rui An and Yupei Zhang and Xuequn Shang},
keywords = {Learning path recommendation, Reinforcement learning, Offline reinforcement learning, Extrapolation errors, Recommendation systems},
abstract = {Learning path recommendation refers to the application of interactive recommendation systems in the field of education, aimed at optimizing learning outcomes while minimizing the workload of learners, teachers, and curriculum designers. Reinforcement Learning (RL) has proven effective in capturing and modeling the complex interactions among course activities, learner behaviors, and educational outcomes. Therefore, combining the two approaches presents endless possibilities for personalized education through the use of interactive recommendation systems in the education domain. However, traditional RL algorithms require extensive interaction with the environment during the training phase. Using unverified recommendation logic in interactions with actual students can give rise to unmanageable problems and hinder effective performance in an educational setting. This is because extrapolation introduces substantial evaluation errors that result in recommendations deviating significantly from the actual educational requirements. To address this limitation, we propose a novel method of offline reinforcement learning called Doubly Constrained deep Q-learning Network (DCQN). This method utilizes two generative models to fit existing student historical interaction data, which in turn, constrains the original policy network to generate new actions based on past interactions, avoiding the occurrence of overestimated actions and reducing extrapolation errors. Empirical results on demonstrate that this approach performs better than existing techniques across D4RL, i.e., datasets for deep data-driven reinforcement learning and real educational datasets.}
}
```

<a id="cite-Gao_Yang_Chi_2024"></a>

## Gao_Yang_Chi_2024

```bibtex
@article{Gao_Yang_Chi_2024, title={Get a Head Start: On-Demand Pedagogical Policy Selection in Intelligent Tutoring}, volume={38}, url={https://ojs.aaai.org/index.php/AAAI/article/view/29102}, DOI={10.1609/aaai.v38i11.29102}, abstractNote={Reinforcement learning (RL) is broadly employed in human-involved systems to enhance human outcomes. Off-policy evaluation (OPE) has been pivotal for RL in those realms since online policy learning and evaluation can be high-stake. Intelligent tutoring has raised tremendous attentions as highly challenging when applying OPE to human-involved systems, due to that students’ subgroups can favor different pedagogical policies and the costly procedure that policies have to be induced fully offline and then directly deployed to the upcoming semester. In this work, we formulate on-demand pedagogical policy selection (ODPS) to tackle the challenges for OPE in intelligent tutoring. We propose a pipeline, EduPlanner, as a concrete solution for ODPS. Our pipeline results in an theoretically unbiased estimator, and enables efficient and customized policy selection by identifying subgroups over both historical data and on-arrival initial logs. We evaluate our approach on the Probability ITS that has been used in real classrooms for over eight years. Our study shows significant improvement on learning outcomes of students with EduPlanner, especially for the ones associated with low-performing subgroups.}, number={11}, journal={Proceedings of the AAAI Conference on Artificial Intelligence}, author={Gao, Ge and Yang, Xi and Chi, Min}, year={2024}, month={Mar.}, pages={12136–12144} }
```

<a id="cite-Che2025"></a>

## Che2025

```bibtex
@Article{Che2025,
author="Che, Lingxuan
and Guo, Pu
and Isleem, Haytham F.
and Wang, Zeyu",
title="The necessity of multimodal feedback for learning effective pedagogical policies with reinforcement learning",
journal="Scientific Reports",
year="2025",
month="Dec",
day="02",
volume="16",
number="1",
pages="454",
abstract="Traditional teaching evaluation methods are often retrospective and coarse-grained, lacking the continuous, moment-to-moment feedback required for real-time pedagogical adaptation in language training. Existing intelligent tutoring systems frequently fail to address this, underutilizing multimodal behavioral signals and leaving a critical gap in understanding whether such signals are essential for learning effective policies. This paper introduces a Reinforcement Learning (RL) framework to solve this problem. We propose a hybrid cognitive-linguistic model using a Proximal Policy Optimization (PPO) actor-critic agent, which operates on a novel 516-dimensional state vector that fuses a 512-dimensional semantic embedding from a pre-trained T5 model with a 4-dimensional vector of simulated cognitive-behavioral signals (correctness, response time, attention, hint request). Tested in a simulated learner environment built on the Tatoeba corpus, our agent autonomously discovers a highly effective policy, achieving a mean episodic reward of 6.563, on par with the optimal heuristic baseline. The identified policy, albeit optimal in the simulation, embodies a counterintuitive method that significantly prioritized task repetition by the learner. Our hypothesis is confirmed by a critical ablation experiment: an agent that is deprived of the cognitive-behavioral signals does not learn, and they are as good as a random baseline (mean reward 5.213). The present work gives conclusive evidence that multimodal cognitive-behavioral cues are not only supplementary but are an inevitable part of learning by adaptive pedagogical agents. We mainly provide validation of a hybrid state representation that allows an RL agent to learn effective teaching strategies, making way for more useful and customized educational technologies.",
issn="2045-2322",
doi="10.1038/s41598-025-29892-5",
url="https://doi.org/10.1038/s41598-025-29892-5"
}
```

<a id="cite-chang2026pearltrainingsocratictutors"></a>

## chang2026pearltrainingsocratictutors

```bibtex
@misc{chang2026pearltrainingsocratictutors,
      title={PEARL: Training Socratic Tutors with Pedagogically Aligned Reinforcement Learning}, 
      author={Qikai Chang and Zhenrong Zhang and Linbo Chen and Pengfei Hu and Jianshu Zhang and Youhui Guo and Jun Du},
      year={2026},
      eprint={2605.29582},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2605.29582}, 
}
```

<a id="cite-macina2026assistancedilemmalearningteach"></a>

## macina2026assistancedilemmalearningteach

```bibtex
@misc{macina2026assistancedilemmalearningteach,
      title={The Assistance Dilemma: Learning to Teach via Multi-Turn Reinforcement Learning}, 
      author={Jakub Macina and Manu Kapur and Mrinmaya Sachan},
      year={2026},
      eprint={2610.06446},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2610.06446}, 
}
```

<a id="cite-Matayoshi_Cosyn_Uzun_Kurd-Misto_2025"></a>

## Matayoshi_Cosyn_Uzun_Kurd-Misto_2025

```bibtex
@article{Matayoshi_Cosyn_Uzun_Kurd-Misto_2025, title={Using a Randomized Experiment to Compare Mastery Learning Thresholds}, volume={17}, url={https://jedm.educationaldatamining.org/index.php/JEDM/article/view/900}, DOI={10.5281/zenodo.15698758}, abstractNote={
Many modern adaptive learning and intelligent tutoring systems implement the principles of mastery learning, where a student must demonstrate mastery of core prerequisite material before working on subsequent content within the system.  Typically in such cases, a set of rules or algorithms is used to determine if a student has sufficiently mastered the concepts in a topic.  In a previous work, we used a quasi-experimental design to investigate the relationship between two different mastery learning thresholds and the forgetting of the learned material.  As a follow-up to this initial study, in the present work, we analyze the results from a randomized experiment---or A\B test---directly comparing these two mastery learning thresholds.  These latest results seemingly agree with those from our initial study, giving evidence for the validity of the conclusions from our original quasi-experiment.  In particular, we find that although students who learn with the higher mastery threshold are less likely to forget the learned knowledge, over time this difference decreases.  Additionally, we build on these analyses by looking at how the relationships between the mastery thresholds change based on other factors, such as the amount of struggle students experience while learning or the subject matter being covered.
}, number={1}, journal={Journal of Educational Data Mining}, author={Matayoshi, Jeffrey and Cosyn, Eric and Uzun, Hasan and Kurd-Misto, Eyad}, year={2025}, month={Jun.}, pages={308–336}}
```

<a id="cite-tithi2026adaptivescaffoldingcognitiveengagement"></a>

## tithi2026adaptivescaffoldingcognitiveengagement

```bibtex
@misc{tithi2026adaptivescaffoldingcognitiveengagement,
      title={Adaptive Scaffolding for Cognitive Engagement in an Intelligent Tutoring System}, 
      author={Sutapa Dey Tithi and Nazia Alam and Tahreem Yasir and Yang Shi and Xiaoyi Tian and Min Chi and Tiffany Barnes},
      year={2026},
      eprint={2602.07308},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2602.07308}, 
}
```

<a id="cite-11520927"></a>

## 11520927

```bibtex
@ARTICLE{11520927,
  author={Suen, Hung-Yue and Hung, Kuo-En},
  journal={IEEE Transactions on Learning Technologies}, 
  title={An Interpretable Closed-Loop Intelligent Tutoring System for Multimodal Affective Feedback in Asynchronous Presentation Training}, 
  year={2026},
  volume={19},
  number={},
  pages={480-491},
  keywords={Feedback;Modeling;Learning (artificial intelligence);Videos;Bars;Eyes;Training;Design methodology;Aging;Speech;Affective computing;artificial intelligence (AI) coaching;automated feedback systems;emotion recognition;human–AI interaction;learning analytics;multimodal behavior modeling;sociocognitive tutoring;XGBoost},
  doi={10.1109/TLT.2026.3693864}}
```

<a id="cite-vanzo-etal-2025-gpt"></a>

## vanzo-etal-2025-gpt

```bibtex
@inproceedings{vanzo-etal-2025-gpt,
    title = "{GPT}-4 as a Homework Tutor Can Improve Student Engagement and Learning Outcomes",
    author = "Vanzo, Alessandro  and
      Pal Chowdhury, Sankalan  and
      Sachan, Mrinmaya",
    editor = "Che, Wanxiang  and
      Nabende, Joyce  and
      Shutova, Ekaterina  and
      Pilehvar, Mohammad Taher",
    booktitle = "Proceedings of the 63rd Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.acl-long.1502/",
    doi = "10.18653/v1/2025.acl-long.1502",
    pages = "31119--31136",
    ISBN = "979-8-89176-251-0"
}
```

<a id="cite-SIBLEY2026100420"></a>

## SIBLEY2026100420

```bibtex
@article{SIBLEY2026100420,
title = {Effectiveness of adaptive versus non-adaptive intelligent tutoring systems in early primary mathematics},
journal = {Computers and Education Open},
volume = {11},
pages = {100420},
year = {2026},
issn = {2666-5573},
doi = {https://doi.org/10.1016/j.caeo.2026.100420},
url = {https://www.sciencedirect.com/science/article/pii/S2666557326000911},
author = {Leonie Sibley and Tobias Berner and Thomas Schmalfeldt},
keywords = {Adaptive learning, Intelligent tutoring system, Mathematics, Primary school},
abstract = {Adaptive intelligent tutoring systems (ITS) are considered promising tools to address increasing heterogeneity in classrooms by tailoring instruction to individual learners. However, prior research often bundles multiple adaptive features, relies on non-equivalent instructional conditions, and predominantly focuses on older learners, limiting conclusions about specific adaptive mechanisms and younger students. To address these limitations, this field experiment investigated the isolated effect of task difficulty adaptation by comparing an adaptive and a non-adaptive ITS in early primary mathematics education among second-grade students (N = 132). Both systems were identical in content, interface, feedback, and hints, differing only in the dynamic adaptation of task difficulty. We hypothesized that the adaptive system would outperform the non-adaptive system regarding students’ outcomes. Students engaged in a 30-minute training session, and pre-post assessments measured learning outcomes, cognitive load, and enjoyment. Additionally, an exploratory latent profile analysis based on motivational and cognitive learner characteristics examined differential effects. Results revealed no significant differences between conditions for learning outcomes, cognitive load, or enjoyment. Exploratory analyses indicated moderation by conscientiousness for subjective difficulty and enjoyment and differences in students' progression through the ITS. Learner profiles did not moderate the effects. These findings suggest that isolated task difficulty adaptation did not yield clear advantages over a non-adaptive system and highlight students' progression through the ITS and individual learner characteristics as promising targets for future research.}
}
```

<a id="cite-wang2026tutorcopilothumanaiapproach"></a>

## wang2026tutorcopilothumanaiapproach

```bibtex
@misc{wang2026tutorcopilothumanaiapproach,
      title={Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise}, 
      author={Rose E. Wang and Ana T. Ribeiro and Carly D. Robinson and Susanna Loeb and Dora Demszky},
      year={2026},
      eprint={2410.03017},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2410.03017}, 
}
```

<a id="cite-Kestin2025"></a>

## Kestin2025

```bibtex
@Article{Kestin2025,
author="Kestin, Greg
and Miller, Kelly
and Klales, Anna
and Milbourne, Timothy
and Ponti, Gregorio",
title="AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting",
journal="Scientific Reports",
year="2025",
month="Jun",
day="03",
volume="15",
number="1",
pages="17458",
abstract="Advances in generative artificial intelligence show great potential for improving education. Yet little is known about how this new technology should be used and how effective it can be compared to current best practices. Here we report a randomized, controlled trial measuring college students’ learning and their perceptions when content is presented through an AI-powered tutor compared with an active learning class. The novel design of the custom AI tutor is informed by the same pedagogical best practices as employed in the in-class lessons. We find that students learn significantly more in less time when using the AI tutor, compared with the in-class active learning. They also feel more engaged and more motivated. These findings offer empirical evidence for the efficacy of a widely accessible AI-powered pedagogy in significantly enhancing learning outcomes, presenting a compelling case for its broad adoption in learning environments.",
issn="2045-2322",
doi="10.1038/s41598-025-97652-6",
url="https://doi.org/10.1038/s41598-025-97652-6"
}
```

<a id="cite-doi:10.1073/pnas.2422633122"></a>

## doi:10.1073/pnas.2422633122

```bibtex
@article{
doi:10.1073/pnas.2422633122,
author = {Hamsa Bastani  and Osbert Bastani  and Alp Sungu  and Haosen Ge  and Özge Kabakcı  and Rei Mariman },
title = {Generative AI without guardrails can harm learning: Evidence from high school mathematics},
journal = {Proceedings of the National Academy of Sciences},
volume = {122},
number = {26},
pages = {e2422633122},
year = {2025},
doi = {10.1073/pnas.2422633122},
URL = {https://www.pnas.org/doi/abs/10.1073/pnas.2422633122},
eprint = {https://www.pnas.org/doi/pdf/10.1073/pnas.2422633122},
abstract = {Generative AI is poised to revolutionize how humans work, and has already demonstrated promise in significantly improving human productivity. A key question is how generative AI affects learning—namely, how humans acquire new skills as they perform tasks. Learning is critical to long-term productivity, especially since generative AI is fallible and users must check its outputs. We study this question via a field experiment where we provide nearly a thousand high school math students with access to generative AI tutors. To understand the differential impact of tool design on learning, we deploy two generative AI tutors: one that mimics a standard ChatGPT interface (“GPT Base”) and one with prompts designed to safeguard learning (“GPT Tutor”). Consistent with prior work, our results show that having GPT-4 access while solving problems significantly improves performance (48\% improvement in grades for GPT Base and 127\% for GPT Tutor). However, we additionally find that when access is subsequently taken away, students actually perform worse than those who never had access (17\% reduction in grades for GPT Base)—i.e., unfettered access to GPT-4 can harm educational outcomes. These negative learning effects are largely mitigated by the safeguards in GPT Tutor. Without guardrails, students attempt to use GPT-4 as a “crutch” during practice problem sessions, and subsequently perform worse on their own. Thus, decision-makers must be cautious about design choices underlying generative AI deployments to preserve skill learning and long-term productivity.}}
```

<a id="cite-KO2026100560"></a>

## KO2026100560

```bibtex
@article{KO2026100560,
title = {Value-sensitive design in action: Designing student-centered intelligent tutoring systems with community college students and instructors},
journal = {Computers and Education: Artificial Intelligence},
volume = {10},
pages = {100560},
year = {2026},
issn = {2666-920X},
doi = {https://doi.org/10.1016/j.caeai.2026.100560},
url = {https://www.sciencedirect.com/science/article/pii/S2666920X26000214},
author = {Eunhye Grace Ko and Joan E. Hughes},
keywords = {Value Sensitive Design (VSD), Intelligent Tutoring System (ITS), Human-centered AI, AI ethics, Human-in-the-loop, Explainable AI},
abstract = {Amidst increased interest in AI ethics in education, we delve into the design of human-centered AI intelligent tutoring systems (ITS) through Value Sensitive Design (VSD). We conducted design activities, engaging in discussions with community college students, instructors, and field experts including developers, and data scientists. The research culminated 16 designs incorporating human-in-the-loop, explainable AI, and privacy controls, emphasizing student-centricity in ITS. The study highlights the historical oversight of student and instructor values in learning platform design, demonstrating how VSD can integrate student-centered perspectives into ITS to promote trust, privacy, and agency, particularly for community college students in developmental courses. For practical insights, the study demonstrates human-centered AI principal application in ITS can fostering more ethical, effective, and student-centric educational technologies. Drawing from authentic learner and instructor experiences, this research offers perspectives on ethically and student-centered ITS design via the VSD process, expanding VSD's application into education.}
}
```

<a id="cite-10.1007/978-3-642-21869-9_129"></a>

## 10.1007/978-3-642-21869-9_129

```bibtex
@InProceedings{10.1007/978-3-642-21869-9_129,
author="Stamper, John C.
and Koedinger, Kenneth R.
and Baker, Ryan S. J. d.
and Skogsholm, Alida
and Leber, Brett
and Demi, Sandy
and Yu, Shawnwen
and Spencer, Duncan",
editor="Biswas, Gautam
and Bull, Susan
and Kay, Judy
and Mitrovic, Antonija",
title="DataShop: A Data Repository and Analysis Service for the Learning Science Community (Interactive Event)",
booktitle="Artificial Intelligence in Education",
year="2011",
publisher="Springer Berlin Heidelberg",
address="Berlin, Heidelberg",
pages="628--628",
abstract="The Pittsburgh Science of Learning Center's DataShop is an open data repository and set of associated visualization and analysis tools. DataShop has data from thousands of students deriving from interactions with on-line course materials and intelligent tutoring systems. The data is fine-grained, with student actions recorded roughly every 20 seconds, and it is longitudinal, spanning semester or yearlong courses. As of April 8, 2011, over 270 datasets are stored including over 58 million student actions and over 165,000 student hours of data. Most student actions are ``coded'' meaning they are not only graded as correct or incorrect, but are categorized in terms of the hypothesized competencies or knowledge components needed to perform that action. DataShop provides repository users a central hub to satisfy long term data management needs. DataShop also has a number of features to facilitate data analysis including a data schema that allows researchers to import data into DataShop or export data from the repository in order to perform additional analysis. DataShop offers a number of online analysis tools to perform functions, such as visualizing student performance and analyzing learning curves. Researchers can export cognitive models, make changes, and upload the changed model for further analysis. One new feature that has been added to DataShop is an easy-to-use API for using web services to access the repository. These web services allow developers to identify data sets in the repository and directly export data from them at the transaction or student step level. In the near future, developers will be able to add new fields back into the repository with the use of our web services for custom fields.",
isbn="978-3-642-21869-9"
}
```

<a id="cite-assistments2010data"></a>

## assistments2010data

```bibtex
@misc{assistments2010data,
  title={Skill-builder Data 2009--2010},
  author={{ASSISTments}},
  year={n.d.},
  howpublished={\url{https://sites.google.com/site/assistmentsdata/home/2009-2010-assistment-data/skill-builder-data-2009-2010}},
  note={Accessed \mbox{2026-10-22}}
}
```

<a id="cite-10.1007/978-3-030-52240-7_13"></a>

## 10.1007/978-3-030-52240-7_13

```bibtex
@InProceedings{10.1007/978-3-030-52240-7_13,
author="Choi, Youngduck
and Lee, Youngnam
and Shin, Dongmin
and Cho, Junghyun
and Park, Seoyon
and Lee, Seewoo
and Baek, Jineon
and Bae, Chan
and Kim, Byungsoo
and Heo, Jaewe",
editor="Bittencourt, Ig Ibert
and Cukurova, Mutlu
and Muldner, Kasia
and Luckin, Rose
and Mill{\'a}n, Eva",
title="EdNet: A Large-Scale Hierarchical Dataset in Education",
booktitle="Artificial Intelligence in Education",
year="2020",
publisher="Springer International Publishing",
address="Cham",
pages="69--73",
abstract="Advances in Artificial Intelligence in Education (AIEd) and the ever-growing scale of Interactive Educational Systems (IESs) have led to the rise of data-driven approaches for knowledge tracing and learning path recommendation. Unfortunately, collecting student interaction data is challenging and costly. As a result, there is no public large-scale benchmark dataset reflecting the wide variety of student behaviors observed in modern IESs. Although several datasets, such as ASSISTments, Junyi Academy, Synthetic and STATICS are publicly available and widely used, they are not large enough to leverage the full potential of state-of-the-art data-driven models. Furthermore, the recorded behavior is limited to question-solving activities. To this end, we introduce EdNet, a large-scale hierarchical dataset of diverse student activities collected by Santa, a multi-platform self-study solution equipped with an artificial intelligence tutoring system. EdNet contains 131,417,236 interactions from 784,309 students collected over more than 2 years, making it the largest public IES dataset released to date. Unlike existing datasets, EdNet records a wide variety of student actions ranging from question-solving to lecture consumption to item purchasing. Also, EdNet has a hierarchical structure which divides the student actions into 4 different levels of abstractions. The features of EdNet are domain-agnostic, allowing EdNet to be easily extended to different domains. The dataset is publicly released for research purposes. We plan to host challenges in multiple AIEd tasks with EdNet to provide a common ground for the fair comparison between different state-of-the-art models and to encourage the development of practical and effective methods.",
isbn="978-3-030-52240-7"
}
```

<a id="cite-NEURIPS2023_67fc628f"></a>

## NEURIPS2023_67fc628f

```bibtex
@inproceedings{NEURIPS2023_67fc628f,
 author = {Liu, Zitao and Liu, Qiongqiong and Guo, Teng and Chen, Jiahao and Huang, Shuyan and Zhao, Xiangyu and Tang, Jiliang and Luo, Weiqi and Weng, Jian},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/075280-1429},
 editor = {A. Oh and T. Naumann and A. Globerson and K. Saenko and M. Hardt and S. Levine},
 pages = {32958--32970},
 publisher = {Curran Associates, Inc.},
 title = {XES3G5M: A Knowledge Tracing Benchmark Dataset with Auxiliary Information},
 url = {https://proceedings.neurips.cc/paper_files/paper/2023/file/67fc628f17c2ad53621fb961c6bafcaf-Paper-Datasets_and_Benchmarks.pdf},
 volume = {36},
 year = {2023}
}
```

<a id="cite-Kuzilek2017"></a>

## Kuzilek2017

```bibtex
@Article{Kuzilek2017,
author="Kuzilek, Jakub
and Hlosta, Martin
and Zdrahal, Zdenek",
title="Open University Learning Analytics dataset",
journal="Scientific Data",
year="2017",
month="Nov",
day="28",
volume="4",
number="1",
pages="170171",
abstract="Learning Analytics focuses on the collection and analysis of learners’ data to improve their learning experience by providing informed guidance and to optimise learning materials. To support the research in this area we have developed a dataset, containing data from courses presented at the Open University (OU). What makes the dataset unique is the fact that it contains demographic data together with aggregated clickstream data of students’ interactions in the Virtual Learning Environment (VLE). This enables the analysis of student behaviour, represented by their actions. The dataset contains the information about 22 courses, 32,593 students, their assessment results, and logs of their interactions with the VLE represented by daily summaries of student clicks (10,655,280 entries). The dataset is freely available at https://analyse.kmi.open.ac.uk/open_datasetunder a CC-BY 4.0 license.",
issn="2052-4463",
doi="10.1038/sdata.2017.171",
url="https://doi.org/10.1038/sdata.2017.171"
}
```

<a id="cite-10.1145/3459637.3482010"></a>

## 10.1145/3459637.3482010

```bibtex
@inproceedings{10.1145/3459637.3482010,
author = {Yu, Jifan and Wang, Yuquan and Zhong, Qingyang and Luo, Gan and Mao, Yiming and Sun, Kai and Feng, Wenzheng and Xu, Wei and Cao, Shulin and Zeng, Kaisheng and Yao, Zijun and Hou, Lei and Lin, Yankai and Li, Peng and Zhou, Jie and Xu, Bin and Li, Juanzi and Tang, Jie and Sun, Maosong},
title = {MOOCCubeX: A Large Knowledge-centered Repository for Adaptive Learning in MOOCs},
year = {2021},
isbn = {9781450384469},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3459637.3482010},
doi = {10.1145/3459637.3482010},
abstract = {The prosperity of massive open online courses provides fodder for plentiful research efforts on adaptive learning. However, current open-access educational datasets are still far from sufficient to meet the need for various topics of adaptive learning. Existing released datasets often cover only small-scale data, lack fine-grained knowledge concepts. They are even difficult to curate and supplement due to platform limitations. In this work, we construct MOOCCubeX, a large, knowledge-centered repository consisting of 4,216 courses, 230,263 videos, 358,265 exercises, 637,572 fine-grained concepts and over 296 million behavioral data of 3,330,294 students, for supporting the research topics on adaptive learning in MOOCs. Licensed by XuetangX, one of the largest MOOC websites in China, we obtain abundant and diverse course resources and student behavioral data and are permitted to make subsequent periodic updates. We propose a framework to accomplish data processing, weakly supervised fine-grained concept graph mining, and data curation to improve usability and richness. Based on the fine-grained concepts, we re-organize the data from the knowledge perspective and acquire more external learning resources from the web. Our repository is now available at https://github.com/THU-KEG/MOOCCubeX.},
booktitle = {Proceedings of the 30th ACM International Conference on Information \& Knowledge Management},
pages = {4643–4652},
numpages = {10},
keywords = {adaptive learning, concept extraction, open-access datasets},
location = {Virtual Event, Queensland, Australia},
series = {CIKM '21}
}
```

<a id="cite-settles-etal-2018-second"></a>

## settles-etal-2018-second

```bibtex
@inproceedings{settles-etal-2018-second,
    title = "Second Language Acquisition Modeling",
    author = "Settles, Burr  and
      Brust, Chris  and
      Gustafson, Erin  and
      Hagiwara, Masato  and
      Madnani, Nitin",
    editor = "Tetreault, Joel  and
      Burstein, Jill  and
      Kochmar, Ekaterina  and
      Leacock, Claudia  and
      Yannakoudakis, Helen",
    booktitle = "Proceedings of the Thirteenth Workshop on Innovative Use of {NLP} for Building Educational Applications",
    month = jun,
    year = "2018",
    address = "New Orleans, Louisiana",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/W18-0506/",
    doi = "10.18653/v1/W18-0506",
    pages = "56--65",
    abstract = "We present the task of \textit{second language acquisition (SLA) modeling}. Given a history of errors made by learners of a second language, the task is to predict errors that they are likely to make at arbitrary points in the future. We describe a large corpus of more than 7M words produced by more than 6k learners of English, Spanish, and French using Duolingo, a popular online language-learning app. Then we report on the results of a shared task challenge aimed studying the SLA task via this corpus, which attracted 15 teams and synthesized work from various fields including cognitive science, linguistics, and machine learning."
}
```

<a id="cite-eedi2026data"></a>

## eedi2026data

```bibtex
@misc{eedi2026data,
  title={Data and Competitions},
  author={{Eedi}},
  year={n.d.},
  howpublished={\url{https://www.eedi.com/data-and-competitions}},
  note={Accessed \mbox{2026-10-22}}
}
```

<a id="cite-macina-etal-2023-mathdial"></a>

## macina-etal-2023-mathdial

```bibtex
@inproceedings{macina-etal-2023-mathdial,
    title = "{M}ath{D}ial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems",
    author = "Macina, Jakub  and
      Daheim, Nico  and
      Chowdhury, Sankalan  and
      Sinha, Tanmay  and
      Kapur, Manu  and
      Gurevych, Iryna  and
      Sachan, Mrinmaya",
    editor = "Bouamor, Houda  and
      Pino, Juan  and
      Bali, Kalika",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2023",
    month = dec,
    year = "2023",
    address = "Singapore",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2023.findings-emnlp.372/",
    doi = "10.18653/v1/2023.findings-emnlp.372",
    pages = "5602--5621"
}
```

<a id="cite-eedi2025qatd"></a>

## eedi2025qatd

```bibtex
@misc{eedi2025qatd,
  title={{Question-Anchored-Tutoring-Dialogues-2k}},
  author={{Eedi}},
  year={2025},
  howpublished={\url{https://huggingface.co/datasets/Eedi/Question-Anchored-Tutoring-Dialogues-2k}},
  note={Accessed \mbox{2026-10-22}}
}
```

<a id="cite-10.1145/2876034.2893409"></a>

## 10.1145/2876034.2893409

```bibtex
@inproceedings{10.1145/2876034.2893409,
author = {Selent, Douglas and Patikorn, Thanaporn and Heffernan, Neil},
title = {ASSISTments Dataset from Multiple Randomized Controlled Experiments},
year = {2016},
isbn = {9781450337267},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/2876034.2893409},
doi = {10.1145/2876034.2893409},
abstract = {In this paper, we present a dataset consisting of data generated from 22 previously and currently running randomized controlled experiments inside the ASSIStments online learning platform. This dataset provides data mining opportunities for researchers to analyze ASSISTments data in a convenient format across multiple experiments at the same time. The data preprocessing steps are explained in detail to inform researchers about how this dataset was generated. A list of column descriptions is provided to define the columns in the dataset and a set of summary statistics are presented to briefly describe the dataset.},
booktitle = {Proceedings of the Third (2016) ACM Conference on Learning @ Scale},
pages = {181–184},
numpages = {4},
keywords = {assistments, dataset, randomized controlled experiments},
location = {Edinburgh, Scotland, UK},
series = {L@S '16}
}
```

<a id="cite-gong2022neuripscompetitioninstructionsguide"></a>

## gong2022neuripscompetitioninstructionsguide

```bibtex
@misc{gong2022neuripscompetitioninstructionsguide,
      title={NeurIPS Competition Instructions and Guide: Causal Insights for Learning Paths in Education}, 
      author={Wenbo Gong and Digory Smith and Zichao Wang and Craig Barton and Simon Woodhead and Nick Pawlowski and Joel Jennings and Cheng Zhang},
      year={2022},
      eprint={2208.12610},
      archivePrefix={arXiv},
      primaryClass={cs.CY},
      url={https://arxiv.org/abs/2208.12610}, 
}
```

<a id="cite-siedahmed2025etrialsempoweringdatadrivendecisions"></a>

## siedahmed2025etrialsempoweringdatadrivendecisions

```bibtex
@misc{siedahmed2025etrialsempoweringdatadrivendecisions,
      title={E-TRIALS: Empowering Data-Driven Decisions to Enhance Computer-Based Learning Platforms}, 
      author={Abubakir Siedahmed and Yanping Pei and Adam C Sales and Neil T Heffernan and Johann Gagnon-Bartsch and Di Zhang and Brendan A. Schuetze and Allison Zengilowski},
      year={2025},
      eprint={2502.10545},
      archivePrefix={arXiv},
      primaryClass={stat.AP},
      url={https://arxiv.org/abs/2502.10545}, 
}
```

<a id="cite-chen2026agentsreadyteachmultistage"></a>

## chen2026agentsreadyteachmultistage

```bibtex
@misc{chen2026agentsreadyteachmultistage,
      title={Are Agents Ready to Teach? A Multi-Stage Benchmark for Real-World Teaching Workflows}, 
      author={Zixin Chen and Peng Liu and Rui Sheng and Haobo Li and Jianhong Tu and Xiaodong Deng and Kashun Shum and Dayiheng Liu and Huamin Qu},
      year={2026},
      eprint={2605.14322},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2605.14322}, 
}
```

<a id="cite-NEURIPS2025_4ec03ed0"></a>

## NEURIPS2025_4ec03ed0

```bibtex
@inproceedings{NEURIPS2025_4ec03ed0,
 author = {Li, Dacheng and Fang, Yunhao and Chen, Yukang and Yang, Shuo and Cao, Shiyi and Wong, Justin and Luo, Michael and Wang, Xiaolong and Yin, Hongxu and Gonzalez, Joseph and Stoica, Ion and Han, Song and Lu, Yao},
 booktitle = {Advances in Neural Information Processing Systems},
 doi = {10.52202/085713-1834},
 editor = {D. Belgrave and C. Zhang and H. Lin and R. Pascanu and P. Koniusz and M. Ghassemi and N. Chen},
 pages = {},
 publisher = {Curran Associates, Inc.},
 title = {WorldModelBench: Judging Video Generation Models As World Models},
 url = {https://proceedings.neurips.cc/paper_files/paper/2025/file/4ec03ed08a3fcb59e1c815b5598beff1-Paper-Datasets_and_Benchmarks_Track.pdf},
 volume = {38, Main Conference},
 year = {2025}
}
```

<a id="cite-pmlr-v306-warrier26a"></a>

## pmlr-v306-warrier26a

```bibtex
@InProceedings{pmlr-v306-warrier26a,
  title = 	 {Benchmarking World-Model Learning with Environment-Level Queries},
  author =       {Warrier, Archana and Nguyen, Dat and Naim, Michelangelo and Jain, Moksh and Liang, Yichao and Schroeder, Karen and Yang, Cambridge and Tenenbaum, Joshua B. and Vollmer, Sebastian Josef and Ellis, Kevin and Tavares, Zenna},
  booktitle = 	 {Proceedings of the 43rd International Conference on Machine Learning},
  pages = 	 {133215--133246},
  year = 	 {2026},
  editor = 	 {Zhang, Tong and Dudik, Miroslav and Jaggi, Martin and Agarwal, Alekh and Li, Sharon and Schuurmans, Dale and Zhu, Jerry and Berkenkamp, Felix and Dong, Hanze and Bietti, Alberto},
  volume = 	 {306},
  series = 	 {Proceedings of Machine Learning Research},
  month = 	 {06--11 Jul},
  publisher =    {PMLR},
  pdf = 	 {https://raw.githubusercontent.com/mlresearch/v306/main/assets/warrier26a/warrier26a.pdf},
  url = 	 {https://proceedings.mlr.press/v306/warrier26a.html},
  abstract = 	 {World models are central to building AI agents capable of flexible reasoning and planning. Yet current evaluations (i) test only properties measurable from observed interactions, such as next-frame prediction or task return, and (ii) do not test whether a learned model supports diverse queries about the environment. In contrast, humans build <em>general-purpose</em> models that can answer many different questions about an environment—including questions that require understanding global structure and counterfactual consequences. We propose <em>WorldTest</em>: a protocol for evaluating whether agents learn models that support multiple <em>environment-level queries</em>—questions whose answers depend on properties of the full environment, not just observed trajectories. Individually, these queries can target properties (e.g., reachability or the effects of interventions) that no single rollout distribution determines. Collectively, they assess model generality across query types. We instantiate WorldTest as <em>AutumnBench</em>, a benchmark of 43 interactive grid-world environments and 129 tasks across three query families for both humans and learning agents. Experiments with 517 human participants and five frontier models on AutumnBench show that humans substantially outperform these models, a gap we attribute to differences in exploration and belief updating.}
}
```

<a id="cite-li2026civworldbenchevaluatinglanguageworld"></a>

## li2026civworldbenchevaluatinglanguageworld

```bibtex
@misc{li2026civworldbenchevaluatinglanguageworld,
      title={CivWorldBench: Evaluating Language World Models in Structured Multi-Agent Sandbox Worlds}, 
      author={Ang Li and Haofei Yu and Zhengwei Tao and Liang Chen and Kuan Li and Miaomiao Li and Chenran Cai and Bin Liang and Jiaxuan You and Kam-Fai Wong},
      year={2026},
      eprint={2610.16450},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2610.16450}, 
}
```

<a id="cite-pmlr-v70-guo17a"></a>

## pmlr-v70-guo17a

```bibtex
@InProceedings{pmlr-v70-guo17a,
  title = 	 {On Calibration of Modern Neural Networks},
  author =       {Chuan Guo and Geoff Pleiss and Yu Sun and Kilian Q. Weinberger},
  booktitle = 	 {Proceedings of the 34th International Conference on Machine Learning},
  pages = 	 {1321--1330},
  year = 	 {2017},
  editor = 	 {Precup, Doina and Teh, Yee Whye},
  volume = 	 {70},
  series = 	 {Proceedings of Machine Learning Research},
  month = 	 {06--11 Aug},
  publisher =    {PMLR},
  pdf = 	 {http://proceedings.mlr.press/v70/guo17a/guo17a.pdf},
  url = 	 {https://proceedings.mlr.press/v70/guo17a.html},
  abstract = 	 {Confidence calibration – the problem of predicting probability estimates representative of the true correctness likelihood – is important for classification models in many applications. We discover that modern neural networks, unlike those from a decade ago, are poorly calibrated. Through extensive experiments, we observe that depth, width, weight decay, and Batch Normalization are important factors influencing calibration. We evaluate the performance of various post-processing calibration methods on state-of-the-art architectures with image and document classification datasets. Our analysis and experiments not only offer insights into neural network learning, but also provide a simple and straightforward recipe for practical settings: on most datasets, temperature scaling – a single-parameter variant of Platt Scaling – is surprisingly effective at calibrating predictions.}
}
```

<a id="cite-pmlr-v48-jiang16"></a>

## pmlr-v48-jiang16

```bibtex
@InProceedings{pmlr-v48-jiang16,
  title = 	 {Doubly Robust Off-policy Value Evaluation for Reinforcement Learning},
  author = 	 {Jiang, Nan and Li, Lihong},
  booktitle = 	 {Proceedings of The 33rd International Conference on Machine Learning},
  pages = 	 {652--661},
  year = 	 {2016},
  editor = 	 {Balcan, Maria Florina and Weinberger, Kilian Q.},
  volume = 	 {48},
  series = 	 {Proceedings of Machine Learning Research},
  address = 	 {New York, New York, USA},
  month = 	 {20--22 Jun},
  publisher =    {PMLR},
  pdf = 	 {http://proceedings.mlr.press/v48/jiang16.pdf},
  url = 	 {https://proceedings.mlr.press/v48/jiang16.html},
  abstract = 	 {We study the problem of off-policy value evaluation in reinforcement learning (RL), where one aims to estimate the value of a new policy based on data collected by a different policy. This problem is often a critical step when applying RL to real-world problems. Despite its importance, existing general methods either have uncontrolled bias or suffer high variance. In this work, we extend the doubly robust estimator for bandits to sequential decision-making problems, which gets the best of both worlds: it is guaranteed to be unbiased and can have a much lower variance than the popular importance sampling estimators. We demonstrate the estimator’s accuracy in several benchmark problems, and illustrate its use as a subroutine in safe policy improvement. We also provide theoretical results on the inherent hardness of the problem, and show that our estimator can match the lower bound in certain scenarios.}
}
```
