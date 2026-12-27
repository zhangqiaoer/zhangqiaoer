<p align="center"><img src="https://raw.githubusercontent.com/zhangqiaoer/zhangqiaoer/refs/heads/main/assets/hero-lifecycle.svg" width="100%" alt="Yuan Zhang — From research to real-world AI" /></p>

<h2 align="center">End-to-End AI Research &amp; Engineering</h2>
<p align="center"><strong>张媛 · Yuan Zhang</strong> &nbsp;·&nbsp; M.S. @ CCNU &nbsp;·&nbsp; Algorithm Intern @ PKU-WIAI (2026)</p>
<p align="center"><a href="#模型研究">Research</a> &nbsp;·&nbsp; <a href="#模型训练与推理部署">Training &amp; Serving</a> &nbsp;·&nbsp; <a href="#agent-与-ai-应用工程">Agents &amp; Applications</a> &nbsp;·&nbsp; <a href="#数据治理与训练数据建设">Data</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Contact</a></p>

以模型研究与后训练为核心，同时关注模型效率、知识增强及智能体工程。从数据与算法出发，将模型能力转化为可部署、可评测、可集成的 AI 应用系统。

## AI 全链路能力

| 能力方向 | 技术实践 |
| :--- | :--- |
| **Data Engineering · 数据工程** | 数据治理、结构化提取、质量门控与训练语料构建 |
| **Model Research · 模型研究** | 多模态表征学习、教师–学生蒸馏、缺失信息恢复与状态提取 |
| **Model Training · 模型训练** | 监督微调、参数高效训练、强化学习、偏好优化与自蒸馏 |
| **Model Serving · 模型部署** | 多卡分布式训练与推理、模型导出、vLLM Serving、KV Cache 与性能评测 |
| **Agent Engineering · 智能体工程** | Dify / LangGraph 工作流编排、知识检索、模型与 API 集成 |
| **AI Applications · 模型应用** | GraphRAG、Text-to-SQL、智能编码、临床证据链质控与文档智能 |

> **Current Focus · [AIHT 2027 课题 1.2](https://yinchao-ms-aiht2027.ms.show/1.2.html)** — Speculative Decoding & On-Policy Distillation：探索投机解码中的拒绝状态提取、在线教师反馈与蒸馏训练，以及模型训练和推理效率的协同优化。

## 模型研究

### [PDP](https://github.com/zhangqiaoer/PDP) · 缺失模态稳健学习与知识蒸馏

**研究目标：** 解决文本、音频或视觉信息缺失时多模态情感分析模型的表征退化问题，使不完整输入下的学生模型有效迁移完整模态教师的知识。

**实验设置：** 基于 Self-MM 多模态架构，MOSI / MOSEI 采用 RoBERTa-Large 与 Data2Vec-Audio 编码器，CH-SIMS 采用中文 RoBERTa 与 HuBERT；在 CMU-MOSI、CMU-MOSEI、CH-SIMS 上评估六种模态缺失组合及 0–0.7 的随机缺失率。

<details>
<summary>查看多层次蒸馏机制图</summary>

<img src="https://raw.githubusercontent.com/zhangqiaoer/zhangqiaoer/refs/heads/main/assets/pdp-method.svg" width="100%" alt="Complete-modality frozen teacher and prompted incomplete-modality trainable student, connected by SCD and NCD representation distillation" />

[查看 SVG 源文件](https://github.com/zhangqiaoer/zhangqiaoer/blob/main/assets/pdp-method.svg)

</details>

- **提示引导恢复：** 以可学习模态提示和可见信息为条件，通过特征反演生成缺失模态表征，替代简单填充。
- **多层次蒸馏：** 样本级对比蒸馏（SCD）约束教师与学生表征，邻域/相似度一致性蒸馏（NCD）保持样本间几何结构。
- **状态蒸馏扩展：** 将部分可观测状态的结构定义、位置校验、序列化与蒸馏目标解耦，并通过受控实验探索拒绝状态提取与蒸馏目标设计。

**方法标签：** `Prompt Tuning` `Teacher–Student Distillation` `Representation Alignment`  
**技术栈：** `Python` `PyTorch` `Transformers` `CUDA`

**实验结果：**
- 仅文本输入、多种子均值：MOSI / MOSEI / CH-SIMS 的 Acc-2 分别达到 **87.17% / 84.89% / 80.53%**；MOSI F1 为 **87.12%**。
- 随机缺失率 0–0.7（8 档平均）：三数据集 Acc-2 分别为 **80.9% / 80.8% / 78.4%**；CH-SIMS 在缺失率 0→0.7 时 Acc-2 仅下降 **4.6 个百分点**（TETFN 为 10.9）。

## 模型训练与推理部署

### [Emotion-RL](https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b) · 多模态 LLM 后训练与策略优化

**研究目标：** 解决模态缺失导致的情感理解不足及生成描述与下游预测不一致问题，使模型能够生成可解释的跨模态语义证据，并通过奖励学习优化情感预测。

**实验设置：** 基于 Emotion-LLaMA / MiniGPT-v2 架构与 Qwen2.5-1.5B-Instruct，采用 LoRA 进行参数高效微调；以 CMU-MOSI、CMU-MOSEI 为主要实验语料，支持 CH-SIMS 中文任务适配。

- **多模态感知建模：** 将音频和视觉特征映射至语言模型空间，通过缺失模态语义想象与结构化情感预测构建可解释推理任务。
- **奖励设计：** 融合情感任务效用、语义一致性与结构化输出约束，通过组内相对优势优化采样策略。
- **后训练算法：** 组织 SFT 冷启动 → 组内候选采样 → 奖励反馈 → 策略更新的训练闭环，实现标准 Clip-GRPO、冻结参考策略 GRPO 与反馈条件化 SDPO 等独立训练路线。

**方法标签：** `SFT` `LoRA` `GRPO` `SDPO` `Reward Shaping`  
**技术栈：** `Python` `PyTorch` `Transformers` `PEFT` `CUDA`

**实验结果：** 在 Qwen2.5-1.5B-Instruct、CMU-MOSEI 验证集缺音频设置的阶段性对照中，Semantic SFT → Semantic GRPO 的 Corr 从 **0.6847 提升至 0.7104**，MAE 从 **0.6586 降至 0.5533**。

### BW-Med · 27B 医疗大模型后训练与分布式推理

**项目目标：** 面向高原疾病临床诊断任务，提升领域模型的诊断能力，并构建从训练、权重导出到大规模推理服务的一体化工程链路。

**实验与部署设置：** Qwen3.8-27B 基座，高原疾病领域诊断指令数据；4 × NVIDIA A100 80GB，TP=4，GPU 总显存容量 320GB。

- **领域对齐：** 基于 SFT、LoRA 与 DPO / ORPO 偏好优化组织多版本模型训练与对照评测。
- **分布式推理：** 使用 vLLM 张量并行、KV Cache 管理及连续批处理机制部署模型，围绕 Prefill / Decode 调度、TTFT、TPOT 与吞吐量组织性能分析。
- **工程闭环：** 串联训练配置、权重合并、推理服务、统一评测与模型版本管理。

**方法标签：** `SFT` `LoRA` `DPO` `ORPO` `Tensor Parallelism` `Continuous Batching`  
**技术栈：** `LLaMA-Factory` `DeepSpeed` `vLLM` `PyTorch` `CUDA / NCCL`

**实验结果：** 同批 757 条高原疾病诊断测试样本中，SFT → ORPO 的主诊断准确率由 **71.9% 提升至 77.5%**（+5.6 个百分点）；完成 27B 模型的 4 卡分布式推理部署。

## Agent 与 AI 应用工程

### [Geo-GraphQA](https://github.com/zhangqiaoer/semantic-graph-query) · 地质灾害 GraphRAG 与工作流

**业务场景：** 地质灾害领域的专业知识检索和多跳关系问答，解决自然语言生成 Cypher 时实体选取不稳定、查询路径冗余及响应耗时较高的问题。

- **实体与关系检索：** 实体锚定、关系邻居语义检索与证据重排，提高检索针对性。
- **查询架构优化：** 从自由生成 Cypher 演进为参数化只读查询与受控二跳扩展，减少无效查询及冗余上下文。
- **工作流编排：** 使用 Dify 串联 HTTP 图检索、`supported` 条件分支、结构化 `records` 注入与回答模型，构建有证据约束的问答链路。[Dify 工作流与 API 接入](https://github.com/zhangqiaoer/semantic-graph-query/blob/main/DIFY_WORKFLOW.md)
- **性能分析：** 基于阶段级 Profiling 定位链路瓶颈，优化检索与生成过程。

**方法标签：** `GraphRAG` `Entity Linking` `Multi-hop Retrieval` `Reranking` `Workflow Orchestration`  
**技术栈：** `Python` `Neo4j` `ChromaDB` `FastAPI` `Dify`

**系统结果：** 同批 110 道地质灾害测试问题，平均端到端响应耗时从 **8.48 s 降至 4.76 s（−43.9%）**，P95 为 **7.07 s**。[早期 Text-to-Cypher 实现](https://github.com/zhangqiaoer/Text-to-cypher)

### [Text-to-ICD](https://github.com/zhangqiaoer/Text-to-ICD) · 多版本临床智能编码

**业务场景：** 面向医院病案编码与医保标准映射，将非标准诊断名称、手术名称和自然语言描述转换为规范临床编码及可追溯的医保映射结果。

<details>
<summary>查看混合检索与约束选码链路</summary>

<img src="https://raw.githubusercontent.com/zhangqiaoer/zhangqiaoer/refs/heads/main/assets/icd-method.svg" width="100%" alt="Clinical text, rule and hybrid retrieval, candidate-constrained LLM selection, and code and evidence output" />

[查看 SVG 源文件](https://github.com/zhangqiaoer/zhangqiaoer/blob/main/assets/icd-method.svg)

</details>

- **版本化编码体系：** 统一组织疾病（ICD-10）与手术（ICD-9-CM-3）编码，支持国家版和湖北省版，并面向更多版本扩展。
- **混合召回与约束选码：** 精确匹配优先，结合 BM25、向量召回、RRF 融合与重排，在候选集合内完成 LLM 选码。
- **可追溯输出：** 关联临床编码、医保映射和原文证据，执行候选一致性及映射冲突校验。

**方法标签：** `Hybrid Retrieval` `RRF` `Reranking` `Constrained Selection`  
**技术栈：** `Python` `FastAPI` `Milvus` `SQLite` `Gradio` `pytest`

**系统成果：** 覆盖 **国家版、湖北省版两套编码版本**及疾病、手术两类编码标准；公开仓库包含 **208 项自动化回归用例**。

### [MedicalQuality](https://github.com/zhangqiaoer/MedicalQuality) · 临床病历证据链质控

**业务场景：** 对诊断、手术及药品相关医学合理性进行质控，识别病历证据缺乏支持、跨文书信息冲突及规则不一致的情况。

- **证据链建模：** 将结构化文书中的诊疗信息组织为可追溯证据，支持基于原文和字段路径的判断说明。
- **混合质控引擎：** 将确定性一致性校验与 LLM 医学合理性评估结合，输出结构化质控结果与证据依据。

**方法标签：** `Evidence Grounding` `Rule-based Validation` `Structured Extraction`  
**技术栈：** `Python` `FastAPI` `Pydantic` `pytest` `LLM API`

**系统成果：** 覆盖 **15 类病历区块**的结构化解析与一致性检查，面向诊断、手术和药品三类质控对象组织证据分析。

### 其他应用与智能体工程实践

- **Text-to-SQL · 地质灾害业务数据问答：** 将自然语言转化为结构化数据库查询，基于 Vanna、DDL、业务文档与问答示例构建 RAG 检索上下文，支持数据统计与多表查询。
- **Document Intelligence · 文档智能与知识工作流：** 面向文档知识检索与写作辅助，集成多级解析、混合检索、HyDE、流式生成与生成工作流。

## 数据治理与训练数据建设

### Clinical Data Pipeline · 大规模医学数据治理

**业务场景：** 面向临床病历语料的训练数据建设，解决多来源异构数据清洗、长文本处理以及大规模模型调用的稳定性问题。

- **并发数据处理：** 异步批处理、结构化提取、数据质量规则与自动化异常恢复。
- **质量控制：** 统一字段规范、程序化质量门控和可追溯归档，支持断点续跑与批次级统计。

**方法标签：** `Data Cleaning` `Quality Gating` `Batch Processing`  
**技术栈：** `Python` `Async IO` `JSON` `LLM API`

**处理成果：** 8 份临床病历表共 **117,251 条**，程序质量检查通过 **113,094 条（96.5%）**。

## 教育经历与荣誉

- **华中师范大学** · 计算机科学与技术硕士（2025.09–2028.06）
- **北京大学武汉人工智能研究院** · 大模型算法实习生（2026.07–2026.12）
- **湖北大学** · 信息安全学士（2021.09–2025.06），专业排名 2/100
- 华为杯中国研究生数学建模竞赛 **国家二等奖** · 蓝桥杯软件赛省二等奖 · 湖北省大学生数学竞赛省三等奖

## 技术栈

| 方向 | 工具与框架 |
| :--- | :--- |
| 模型研究与训练 | Python · PyTorch · Transformers · PEFT · LLaMA-Factory · DeepSpeed |
| 推理部署与并行 | vLLM · CUDA · NCCL · Docker |
| Agent 与工作流 | Dify · LangGraph · LangChain · Vanna |
| 知识检索与存储 | Neo4j · Milvus · ChromaDB · PostgreSQL · SQLite |
| 后端与工程 | FastAPI · Pydantic · Gradio · asyncio · pytest |

---
<p align="center"><a href="https://github.com/zhangqiaoer?tab=repositories">All repositories</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Get in touch</a></p>
