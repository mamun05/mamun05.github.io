+++
title =  "Abdullah Al-Mamun"
date = 2025-11-18T21:30:04+08:00
img = "/images/abdullah_image.jpg"
draft = false
+++

I am a Ph.D. candidate in the Department of Computer Science at Purdue University, advised by Professor [Walid G. Aref](https://www.cs.purdue.edu/people/faculty/aref.html). I expect to graduate in May 2027. My research is at the intersection of Database Systems (Systems, for short) and AI/ML: **ML for Systems** and **Systems for AI**. I envision building the next generation of database systems to tackle the following challenges in agentic AI: (1) Efficiently processing agent-issued queries and (2) Ensuring the trustworthiness of agent-modified data. I have also been fortunate to engage in research collaboration with Professor [Jianguo Wang](https://www.cs.purdue.edu/homes/csjgwang/) and Professor [Chunwei Liu](https://www.cs.purdue.edu/homes/chunwei/).

**I am on the 2026–27 academic job market.**
{.job-market}


[CV [PDF]](Abdullah_Al_Mamun_CV.pdf)
[Scholar](https://scholar.google.com/citations?user=DGPkKrkAAAAJ&hl=en)
[LinkedIn](https://www.linkedin.com/in/mamunabdullahal/)
[ORCID](https://orcid.org/0000-0001-7178-4875)
[Email](mailto:mamuna@purdue.edu)
{.contact-links}

[Research](#research)
[Publications](#publications)
[Teaching](#teaching)
[Talks](#talks-and-presentations)
[Service](#service)
[Education](#education)
[Awards](#awards-and-honors)
{.section-nav}


## Research

{{< pillars title="AI/ML + Systems" left="ML for Systems" left_items="ML-Enhanced Components|#ai-r-tree|[1]; Indexing and Query Processing|#query-tradeoffs|[2, 3]; Learned Multi-dimensional Indexes|#learned-md-indexes|[4]" right="Systems for AI" right_items="Filtered Vector Search|#ifvs|[5]; Branchable Databases|#db-for-agents; Data Trustworthiness|#db-for-agents" base="Design Principles: Instance-Optimization | Extensibility" >}}

I build ML-enhanced system components often using two design principles: (1) **Instance-Optimization**: custom-tailoring components to specific data and query workloads and (2) **Extensibility**: augmenting existing components rather than replacing them.
I am now extending instance-optimization to agentic workloads involving branchable databases. As autonomous AI agents gain write access to databases, I pose the following question: *Should we trust the data retrieved from an agent-modified database, and if so, to what degree?* 
My long-term goal is to build **instance-optimized and trustworthy database systems for AI agents**.


**ML for Systems**

- {{< anchor "ai-r-tree" >}}1. **The AI+R-tree: An Instance-Optimized R-tree** ([MDM'22](https://ieeexplore.ieee.org/abstract/document/9861112)). An *overlap ratio* classifier routes high-overlap range queries to a learned index (the AI-tree) and low-overlap queries to a traditional R-tree. Up to 5× faster than a traditional disk-based R-tree.
- {{< anchor "query-tradeoffs" >}}2. **Query Processing Tradeoffs** ([GeoAI@SIGSPATIAL'25](https://dl.acm.org/doi/10.1145/3764912.3770834)). Supporting dynamic query workloads, investigation on ML model selection, designing a custom loss function tailored to the requirements of query processing, and up to 5.4× faster under dynamic workloads with up to 99% recall.
- {{< anchor "extensibility" >}}3. **Extensibility of Learned Indexes** (in preparation). How many ways can a learned one-dimensional index be extended to multi-dimensional spaces without modifying it? Multi-dimensional variants of ALEX, LIFT, LIPP, and PGM, built with five extension approaches and compared under read-only, write-only, and mixed workloads.
- {{< anchor "learned-md-indexes" >}}4. **Learned Multi-dimensional Indexes: Survey and Tutorials** ([ACM CSUR'25](https://dl.acm.org/doi/full/10.1145/3768575), [SIGMOD'25](https://dl.acm.org/doi/abs/10.1145/3722212.3725639), [SIGSPATIAL'20](https://dl.acm.org/doi/abs/10.1145/3397536.3426358)). The first survey article on the subject, a taxonomy of 100+ one- and multi-dimensional learned indexes, and 10 future research directions.
{.research-refs}


**Systems for AI**

- {{< anchor "ifvs" >}}5. **iFVS: Towards Instance-Optimized Filtered Vector Search** ([arXiv'26](https://arxiv.org/abs/2607.22922)). Filtered vector search (FVS) is a key data retrieval operation in modern AI systems. iFVS generates a query- and filter-aware codebook to achieve better QPS-recall tradeoffs over quantized vector data. iFVS generates query- and filter-aware codebooks to improve the QPS–recall tradeoffs over quantized vector data.
{.research-refs}

**Future Directions**

- {{< anchor "robust-indexes" >}} **Robust and Deployable Learned Multi-dimensional Indexes**. keeping learned multi-dimensional indexes robust to changes in data and query workloads, and an easy-to-adopt framework for plugging them into real systems. 
- {{< anchor "db-for-agents" >}} **Instance-Optimized and Trustworthy Systems for Agents**. instance-optimized indexing and query processing for branchable databases, and native support for data (not code) verification that agents have modified.



## Publications

### Recent Publications

#### arXiv / In Preparation

- **Abdullah Al-Mamun**, Yeasir Rayhan, and Walid G. Aref. ["iFVS: Towards Instance-Optimized Filtered Vector Search."](https://arxiv.org/abs/2607.22922) (arXiv/preprint), 2026. 
- **Abdullah Al-Mamun**, Lu Xing, and Walid G. Aref. ["On the Extensibility of Learned Indexes From the One- to Multi-dimensional Spaces."](#) (In preparation), 2026. 

#### Published

- **Abdullah Al-Mamun**, Hao Wu, Qiyang He, Jianguo Wang, and Walid G. Aref. ["A Survey of Learned Indexes for the Multi-dimensional Space."](https://dl.acm.org/doi/full/10.1145/3768575) ACM Computing Surveys (CSUR), Volume 58, Issue 4, pp. 1-37, 2025. 

- **Abdullah Al-Mamun**, Jianguo Wang, and Walid G. Aref. ["Learned Indexes From the One-dimensional to the Multi-dimensional Spaces: Challenges, Techniques, and Opportunities."](https://dl.acm.org/doi/abs/10.1145/3722212.3725639) In Companion of the International Conference on Management of Data (SIGMOD, **Tutorial Track**), pp. 788-796, 2025. 

- **Abdullah Al-Mamun**, Ch. Md. Rakin Haider, and Walid G. Aref. ["Query Processing Tradeoffs over an ML-Enhanced R-tree."](https://dl.acm.org/doi/10.1145/3764912.3770834) In Proceedings of the 8th ACM SIGSPATIAL International Workshop on AI for Geographic Knowledge Discovery (GeoAI@SIGSPATIAL), pp. 174-184, 2025. 

- **Abdullah Al-Mamun**, Ch. Md. Rakin Haider, Jianguo Wang, and Walid G. Aref. ["The “AI+ R”-tree: An Instance-optimized R-tree."](https://ieeexplore.ieee.org/abstract/document/9861112) In Proceedings of the 23rd IEEE International Conference on Mobile Data Management (MDM), pp. 9-18. IEEE, 2022. 

- **Abdullah Al-Mamun**, Hao Wu, and Walid G. Aref. ["A Tutorial on Learned Multi-dimensional Indexes."](https://dl.acm.org/doi/abs/10.1145/3397536.3426358) In Proceedings of the 28th International Conference on Advances in Geographic Information Systems (SIGSPATIAL, **Tutorial Track**), pp. 1-4, 2020.


{{< details summary="Prior Publications" >}}
- **Abdullah Al-Mamun**, Antonina Kolokolova, Dan Brake. ["Detecting Contextual Anomalies from Time-Changing Sensor Data Streams."](https://aaltodoc.aalto.fi/server/api/core/bitstreams/cc7d9835-8c31-4001-852d-dcb00ebca518/content#page=17) In Proceedings of the Doctoral Consortium of the 25th ECML PKDD, p.13, 2015. [(M.Sc. Thesis](https://hdl.handle.net/20.500.14783/14572)-Related)

- SM Sarwar, and **Abdullah Al-Mamun**. ["Next Word Prediction for Phonetic Typing by Grouping Language Models."](https://ieeexplore.ieee.org/abstract/document/7477536) In Proceedings of the 2nd International Conference on Information Management (ICIM), 73-76, 2016.

- UH Billah, SM Sarwar, and **Abdullah Al-Mamun**. ["Personalized Language Models for Computer-mediated Communication."](https://ceur-ws.org/Vol-1625/) In Proceedings of the 3rd Workshop on Concept Discovery in Unstructured Data (CDUD@CLA), 2-12, 2016.

- SM Sarwar, MA Abedin, AHM Ullah, and **Abdullah Al-Mamun**. ["Personalized Query Expansion for Web Search Using Social Keywords."](https://dl.acm.org/doi/abs/10.1145/2539150.2539266) In Proceedings of International Conference on Information Integration and Web-based Applications \& Services (iiWAS), pp. 610-614, 2013.

- **Abdullah Al-Mamun**, MA Abedin, Md. Al Arman, MA Mottalib, Mohammad Rezwanul Huq. ["Mining Data Streams from a Higher Level of Abstraction: A Class Window Approach."](https://link.springer.com/chapter/10.1007/978-3-642-25483-3_38) In proceedings of International Conference on Informatics Engineering and Information Science (ICIEIS), pp. 461-469, 2011. (B.Sc. Thesis-Related)
{{< /details >}}




## Teaching

{{< pillars title="Each Course" left="Human-Only Component" left_items="Critical Thinking; Solid Foundational Knowledge; Problem Solving Without AI" right="AI-Assisted Component" right_items="Problem Solving Using AI; Learning to Verify Solutions; Responsible Use of AI" base="Tailor to Class Size and Course Level | Redesign Assessment" >}}

Each course I teach will have two components: (1) **Human-Only**: thinking critically and solving problems without AI and (2) **AI-Assisted**: effectively and responsibly using AI to solve problems. Learning to verify AI-generated outputs is an integral part of the latter component. I envision custom-tailoring each course to its learning outcomes, class size, and the students’ academic level. I believe that traditional assessment methods and criteria should also be redesigned.

**Instructor**

CS 348: Information Systems [[Course Page]](teaching/cs348/)
- In Spring 2023, I became an instructor through a highly selective teaching fellowship program that offers distinguished TAs the opportunity to teach an undergraduate course. My faculty mentor was Professor [Hisham R. Benotman](https://www.cs.purdue.edu/people/faculty/hbenotma.html).
- Class size: 221 students
- Teaching staff: 6 GTAs


**Graduate Teaching Assistant**

- CS 448: [Introduction to Relational Database Systems](https://catalog.purdue.edu/preview_course_nopop.php?catoid=19&coid=226846&_ga=2.252176705.956858481.1793114189-1400163613.1712554502)

- CS 348: [Information Systems](https://catalog.purdue.edu/preview_course_nopop.php?catoid=19&coid=226832&_ga=2.178703084.956858481.1793114189-1400163613.1712554502)


## Talks and Presentations
**Tutorials**
- [ACM SIGMOD (90 minutes)](https://2025.sigmod.org/sigmod_tutorials.shtml) [[Slides]](Learned_Index_SIGMOD25_Tutorial.pdf): 2025
- [ACM SIGSPATIAL (60 minutes)](https://sigspatial2020.sigspatial.org/program/) [[Slides & Video]](https://www.cs.purdue.edu/homes/aref/learned-indexes-tutorial.html): 2020

**Invited Talk**
- Institute for Advanced Computer Studies (UMIACS) Lecture Series, University of Maryland (60 minutes) [[Slides & Video]](https://spatialhandling-lectureseries.umiacs.io/talks/l0401/): 2021 (Host: Professor [Hanan Samet](https://www.cs.umd.edu/~hjs/))

**Workshop/Conference Presentations**
- [GeoAI@SIGSPATIAL (~15 minutes)](https://sigspatial2025.sigspatial.org/workshop/) [[Slides]](GeoAI_25_Slides_Final.pdf): 2025
- [IEEE MDM (~15 minutes)](https://mdm2022.cs.ucy.ac.cy/index.html@p=242417.html) [[Slides & Video]](https://www.youtube.com/embed/zs0nzjAWh_Q): 2022

## Service

**Journal Review**
- [IEEE Transactions on Knowledge and Data Engineering (TKDE)](https://www.computer.org/csdl/journal/tk): 2025, 2026

**External Review**
- [International Conference on Very Large Data Bases (VLDB'27)](https://vldb.org/2027/): 2026
- [International Conference on Management of Data (SIGMOD’27)](https://2027.sigmod.org/): 2026

## Education

- Ph.D. in Computer Science, Purdue University, USA (**expected: May 2027**)

- M.Sc. in Computer Science, Memorial University of Newfoundland, Canada

- B.Sc. in Computer Science, Islamic University of Technology, Bangladesh


## Awards and Honors

- Summer 2025: Microsoft-sponsored fellowship, [EDBT'25 Summer School on AI & Data Management](https://dmai.cs.ucy.ac.cy/index.html).

- Fall 2022-Spring 2023: Graduate Teaching Fellow, Department of Computer Science, Purdue University.

- Spring 2023: Graduate Teaching Award, Department of Computer Science, Purdue University.

- Summer 2018: Summer Research Grant, Purdue University.

- 2015: Fellow of the School of Graduate Studies, Memorial University of Newfoundland.