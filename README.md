<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yuan Zhang — AI Research &amp; Engineering, animated latent space" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center"><strong>张媛 · Yuan Zhang</strong> &nbsp;·&nbsp; M.S. @ CCNU &nbsp;·&nbsp; Algorithm Intern @ PKU-WIAI (2026)</p>
<p align="center"><a href="#研究方向">研究方向</a> &nbsp;·&nbsp; <a href="#核心研究与系统实践">核心项目</a> &nbsp;·&nbsp; <a href="#工程实践">工程实践</a> &nbsp;·&nbsp; <a href="#教育经历与荣誉">教育经历</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Contact</a></p>

致力于连接 **模型学习与高效 AI 系统**，从知识蒸馏、策略优化到分布式推理与面向真实业务的智能系统构建。

## 研究方向

- **Knowledge Distillation & Representation Learning** — 教师—学生知识迁移、状态提取、中间表征对齐与蒸馏目标设计。
- **LLM Post-Training & Policy Optimization** — 监督冷启动、在线候选采样、奖励建模、策略优化与自蒸馏。
- **Efficient Inference & AI Systems** — 分布式模型服务、Tensor Parallelism、KV Cache 管理、连续批处理与推理性能分析。

> **Current Research Focus · [AIHT 2027 / 课题 1.2](https://yinchao-ms-aiht2027.ms.show/1.2.html)** — Speculative Decoding & On-Policy Distillation：面向提议 token 的教师验证、拒绝状态提取与对齐、在线蒸馏数据构建及推理接受率优化。

## 核心研究与系统实践

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zhangqiaoer/PDP"><img src="./assets/card-pdp.svg" width="100%" alt="PDP: 87.17% Acc-2, 87.12% F1 on CMU-MOSI text-only input" /></a>
<h3><a href="https://github.com/zhangqiaoer/PDP">PDP</a> · Knowledge Distillation</h3>
<p>构建提示引导的缺失状态恢复与多层次教师—学生蒸馏框架，通过样本级语义一致性与邻域结构对齐实现有效知识迁移；围绕拒绝状态设计结构化建模、状态校验与蒸馏目标的独立机制验证。</p>
<p><code>Teacher–Student</code> <code>Representation Alignment</code> <code>PyTorch</code></p>
</td>
<td width="50%" valign="top">
<img src="./assets/card-bwmed.svg" width="100%" alt="BW-Med: 27B model, four A100 80GB GPUs, tensor parallelism 4, aggregate 320GB GPU capacity" />
<h3>BW-Med · Distributed LLM Serving</h3>
<p>构建 27B 级领域模型后训练、权重合并与分布式推理服务的完整链路，基于 vLLM 张量并行部署，利用 KV Cache 管理、Continuous Batching 与 Prefill/Decode 调度机制组织推理服务，以 TTFT、TPOT 和吞吐量为性能评估维度。</p>
<p><strong>71.9% → 77.5%</strong> 主诊断准确率（SFT vs ORPO，同批 757 条测试样本）。</p>
<p><code>LoRA</code> <code>DPO / ORPO</code> <code>vLLM</code> <code>TP=4</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b"><img src="./assets/card-emotion.svg" width="100%" alt="Emotion-RL: Three policy training routes, GRPO, Ref-GRPO, SDPO" /></a>
<h3><a href="https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b">Emotion-RL</a> · Policy Optimization</h3>
<p>构建多模态 LLM 后训练闭环，贯通 SFT 冷启动、在线候选生成、多维奖励反馈与策略更新；集成 GRPO、参考策略约束及自蒸馏训练路线，支持独立候选评分与策略目标验证。</p>
<p><code>SFT</code> <code>GRPO</code> <code>SDPO</code> <code>Transformers</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/zhangqiaoer/semantic-graph-query"><img src="./assets/card-graph.svg" width="100%" alt="Geo-GraphQA benchmark: -43.9% mean latency from 8.48s to 4.76s over 110 queries; P95 7.07s" /></a>
<h3><a href="https://github.com/zhangqiaoer/semantic-graph-query">Geo-GraphQA</a> · System Optimization</h3>
<p>重构知识图谱问答链路，将自由生成查询演进为实体锚定、参数化查询、受控多跳扩展与证据重排；结合阶段级 Profiling 优化检索与推理路径，在同批 110 题中平均响应耗时降低 <strong>43.9%</strong>。</p>
<p><code>GraphRAG</code> <code>Reranking</code> <code>Neo4j</code> <code>Profiling</code> · <a href="https://github.com/zhangqiaoer/Text-to-cypher">Text-to-Cypher</a></p>
</td>
</tr>
</table>

## 工程实践

<img src="./assets/engineering.svg" width="100%" alt="Clinical coding: national and Hubei editions; clinical data processing: 117,251 records, 96.5% passed automated checks" />

| 项目 | 核心技术与成果 |
| :--- | :--- |
| **[Text-to-ICD](https://github.com/zhangqiaoer/Text-to-ICD)** | 多版本临床编码智能推荐系统，覆盖国家版和湖北省版 ICD-10 / ICD-9-CM-3，融合规则匹配、稀疏与稠密检索、重排、受限 LLM 选码、医保映射与证据核验，面向不同标准版本扩展。 |
| **[MedicalQuality](https://github.com/zhangqiaoer/MedicalQuality)** | 临床证据链质控引擎，覆盖 15 类病历区块，将结构化信息提取、分批并行模型评估、原文证据定位与确定性校验串联，支持可追溯的合理性分析。 |
| **Clinical Data Pipeline** | 异步并发的大规模医学数据治理链路，集成断点续跑、质量门控与结构化归档，处理 117,251 条病历，113,094 条通过程序检查。 |
| **Document Intelligence** | 多级文档解析、混合检索、HyDE、流式生成与写作辅助，打通文档理解、知识检索及生成工作流。 |

## 教育经历与荣誉

- **华中师范大学 · 计算机科学与技术硕士**（2025.09–2028.06）
- **北京大学武汉人工智能研究院 · 大模型算法实习生**（2026.07–2026.12）
- **湖北大学 · 信息安全学士**（2021.09–2025.06），专业排名 2/100
- **华为杯中国研究生数学建模竞赛国家二等奖** · 蓝桥杯软件赛省二等奖 · 湖北省大学生数学竞赛省三等奖

## 技术栈

| Model Learning | Inference & Systems | Retrieval & Engineering |
| :--- | :--- | :--- |
| PyTorch · Transformers · LLaMA-Factory · DeepSpeed · LoRA · GRPO | vLLM · CUDA / NCCL · Tensor Parallelism · KV Cache · Benchmarking | Python · FastAPI · Docker · Neo4j · Milvus · ChromaDB |

---
<p align="center"><a href="https://github.com/zhangqiaoer?tab=repositories">All repositories</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Get in touch</a></p>
