<!-- Hero Banner (Auto Dark / Light) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yuan Zhang - LLM Post-Training, Distillation and Inference" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="mailto:zhangqiao5e5e@gmail.com"><img src="https://img.shields.io/badge/Email-zhangqiao5e5e%40gmail.com-0D9488?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/PKU--WIAI-LLM%20Algorithm%20Intern-2563EB?style=flat-square" alt="PKU-WIAI" />
  <img src="https://img.shields.io/badge/CCNU-M.S.%20in%20CS%20(Top%203%25)-4F46E5?style=flat-square" alt="CCNU" />
  <img src="https://img.shields.io/badge/Location-Wuhan%2C%20China-D97706?style=flat-square" alt="Wuhan" />
  <img src="https://img.shields.io/badge/Huawei%20Cup-National%202nd%20Prize-B91C1C?style=flat-square" alt="Huawei Cup" />
</p>

**张媛（Yuan Zhang）**｜华中师范大学计算机科学与技术硕士（保研）｜北京大学武汉人工智能研究院 大模型算法实习生（2026.07 – 2026.12）

**方向**　LLM 后训练与对齐（SFT / DPO / GRPO）· 多模态缺失表征与知识蒸馏 · 推理服务（vLLM 张量并行 / 高并发批处理）· 知识图谱与临床编码检索　｜　**联系**　[Email](mailto:zhangqiao5e5e@gmail.com) · [GitHub](https://github.com/zhangqiaoer)

围绕**「缺失 / 不可观测输入下的表征恢复与蒸馏」**做了一系列工作：把缺失模态提示引导蒸馏（PDP）抽象为可迁移的组件，并接入投机解码**拒绝状态**场景验证数据通路；同时在实习中完成医疗大模型的对齐范式对比、十万级病历批处理、Neo4j 图谱检索与临床证据链质控。

---

## 01 / 当前关注

**对应课题**　AIHT 2027 方向一 1.2「面向投机解码在线蒸馏的拒绝状态提取」· 方向二 2.2「投机解码蒸馏与自适应 Serving」

- 在投机验证路径中区分**已接受前缀 / 首个拒绝 / 未采用后缀**，把拒绝位置的状态连同元数据导出为可核验样本。
- 把 PDP 的提示引导状态反演 + 教师—学生蒸馏目标迁移到拒绝状态场景：`distill/objectives.py` 与 `examples/rejection_state_distillation.py` 已跑通「状态提取 → 校验 → 蒸馏 → 草稿参数更新」数据通路。
- 接入草稿模型训练链路（Speculators），验证 loss 掩码与参数更新，并分别测量**接受率、损失、导出 / 校验开销**。
- 先做到「导出一条可核验的拒绝状态样本并证明索引与判定对齐」，再谈训练收益与 Serving 侧收益。

> **对缺失 / 拒绝状态的理解**　缺失模态与「被拒绝的 token」本质是同一类问题：**部分状态不可见**。PDP 用可学习提示与反演生成器补全缺失模态，用 SCD（逐样本对齐）+ NCD（样本间结构对齐）把学生拉向完整模态教师；迁移到拒绝状态时，难点不在「把隐藏状态拿出来」，而在**在正确的位置拿出属于正确 token 的那一行**——形状对不代表语义对，错位一位不会报错，只会安静地训坏草稿模型。

---

## 02 / 核心结果

| 方向 | 配置 | 实测结果 |
| :--- | :--- | :--- |
| **缺失模态蒸馏（PDP）** | CMU-MOSI / MOSEI / CH-SIMS · 多种子均值 | MOSI 仅文本 Acc-2 **87.17%**（MS 85.42 / DP 86.73）；SIMS 缺失率 0.0→0.7 时 Acc-2 仅降 **4.6pt**（TETFN 10.9pt / MPLMM 5.5pt） |
| **拒绝状态蒸馏数据通路** | 玩具语言模型（vocab 64 / hidden 32 / K=6 / 60 步 · 5 种子） | 损失 **0.1078 → 0.0156（−85.5%）**；接受率 **0.062 → 0.258**；损坏样本检出 **6/6**；导出 + 校验 **0.549 ms/状态** |
| **对齐范式权衡（BW-Med）** | Qwen + `LLaMA-Factory` · 445 例测试 | 多诊断 + 身份版 F1 **0.5580** / 身份召回 **93.75%**；单诊断 + 问答 + 身份版 F1 **0.8382** / 身份召回 72.92%（**−20.8pt**） |
| **数据工程并发调优** | 8 份病历表 · 117,251 条 · 同批 64 条压测 | 20 路 **15.98 条/分钟** vs 25 路 16.26 条/分钟（+1.8% 但超时）→ **定档 20 路**；程序检查通过 **113,094 条（96.5%）** |
| **图谱检索优化** | Neo4j · 110 题同批对照 | 平均耗时 **8.48s → 4.76s（−43.9%）**；P95 **15.29s → 7.07s（−53.8%）** |
| **临床编码（Text-to-ICD）** | 规则直通 + BM25/向量/RRF/Rerank + LLM 选码 | 标准名唯一命中 **2.72 ms** 直通（不调 LLM）；**208** 项 pytest 用例通过 |
| **证据链质控（MedicalQuality）** | 20 项 P0 确定性规则 · JSON Schema · 引文定位 | 10 例 **105 条**用药记录真实模型联测；**93** 项离线回归用例（Mock LLM） |
| **论文 / 竞赛** | 缺失模态提示微调（一作）· 华为杯 | ESWA（中科院一区 TOP）**在投**；第二十三届中国研究生数学建模竞赛 **国家二等奖** |

> <sub>口径说明：拒绝状态一行来自 <code>scripts/benchmark_rejection_state.py</code> 的合成张量基准，用于验证数据通路正确性与开销，<b>不代表真实 LLM 的接受率或推理加速</b>；情感分析一行来自 MOSI / MOSEI / SIMS 实验口径。</sub>

---

## 03 / 开源仓库

| 仓库 | 定位 | 关键点 | 技术栈 |
| :--- | :--- | :--- | :--- |
| [**PDP**](https://github.com/zhangqiaoer/PDP) | 缺失模态多模态情感分析 + 提示引导蒸馏 | 6 种缺失模式统一建模；SCD + NCD + 软目标三类蒸馏损失；**拒绝状态蒸馏**迁移组件与基准脚本 | `PyTorch` `Self-MM` `MOSI / MOSEI / SIMS` |
| [**Emotion-RL**](https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b) | 多模态情感理解的后训练 RL 框架 | SFT 冷启动 → Group Rollout → Reward → GRPO 更新；任务 / 语义 / 格式奖励组合；134 commits | `Qwen` `LoRA` `GRPO` `SDPO` |
| [**Text-to-ICD**](https://github.com/zhangqiaoer/Text-to-ICD) | 临床文本疾病与手术智能编码 | 规则精确直通 + 混合召回重排 + LLM 受限选码 + 原文证据核验 + 医保精确映射；证据不足显式降级 `need_review` | `FastAPI` `Milvus` `BM25 / RRF` `Gradio` |
| [**semantic-graph-query**](https://github.com/zhangqiaoer/semantic-graph-query) | 地质灾害知识图谱实体锚定检索 | 不让 LLM 写 Cypher：受约束 `RetrievalPlan` + 固定只读参数化查询；受控二次展开；bge-m3 粗排 + Cross-Encoder 精排；41 commits | `Neo4j` `bge-m3` `ChromaDB` `FastAPI` |
| [**MedicalQuality**](https://github.com/zhangqiaoer/MedicalQuality) | 临床证据链辅助质控 | 本地隐私清洗 → P0 确定性一致性检查 → 分批并行模型评价 → 引文定位核验；5 种调试任务；93 项回归 | `FastAPI` `Gradio` `JSON Schema` |
| [**Text-to-cypher**](https://github.com/zhangqiaoer/Text-to-cypher) | 图谱自然语言查询（自由 Cypher 路线） | 业务 Schema 约束 + 双路语义召回 + 主备模型切换 + 只读校验 + 单次纠错重试；与上者构成两条路线对照 | `Neo4j` `ChromaDB` `bge-m3` |

---

## 04 / 实习经历 · 北京大学武汉人工智能研究院

> **大模型算法实习生** &nbsp;·&nbsp; `2026.07 – 2026.12` &nbsp;·&nbsp; 武汉

- 🩺 **BW-Med 高原医疗模型训练与部署**：以 Qwen 系列为基座、`LLaMA-Factory` 为训练框架，完成 **13,602** 条诊断 / **104,010** 条多轮问诊 / **366** 条身份数据的数据组织与配比实验；对比 SFT/LoRA、DPO/ORPO 及不同采样回放配比，在 445 例测试中定位「身份适配 vs 诊断能力」权衡边界（F1 **0.5580 ↔ 0.8382**，身份召回 **93.75% ↔ 72.92%**）；完成权重合并与 `vLLM` 多卡张量并行推理联调，排查 NCCL / CUDA 多卡故障。
- 🗂️ **同济病历数据工程与大模型批处理**：8 份病历表 **117,251** 条记录全文去标识与结构化清洗；同批 64 条压测对比 20 路（**15.98 条/分钟**）与 25 路（16.26 条/分钟，+1.8% 但出现超时），据此定档 **20 路**正式并发；结合超时隔离与故障退避，程序检查通过 **113,094 条（96.5%）**。
- 🕸️ **Geo-GraphQA & Text-to-ICD 检索排序优化**：接入 Neo4j 真实图谱，将全局互斥分组改为局部语义邻域 + 受控多跳，110 题同批对照平均耗时 **8.48s → 4.76s（−43.9%）**、P95 **15.29s → 7.07s（−53.8%）**；参与 BM25 + 稠密向量 + RRF + Reranker 混合召回与跨片段引用归属修复，**208** 项回归通过。
- 📋 **Clinical QC Engine 临床证据链质控**：20 项前置规则、JSON Schema 结构化输出与逐条引文原文定位调试；完成 10 例 **105 条**用药记录真实模型联测，**89** 项自动化测试通过。

---

## 05 / 教育背景与论文荣誉

- 📘 **华中师范大学** · 计算机科学与技术（硕士，保研） &nbsp;`2025.09 – 2028.06`
  - 研究方向：深度学习、自然语言处理、多模态情感分析、大模型微调与应用
  - 📄 **ESWA（中科院一区 TOP）在投**：*Prompt the Missing: Distilled Prompt Tuning for Incomplete Multimodal Sentiment Analysis*
- 💻 **湖北大学** · 信息安全（学士） &nbsp;`2021.09 – 2025.06`
  - 专业排名 **2/100（前 3%）** · CET-6 **575**

#### 🏆 竞赛与荣誉

- 🏆 **第二十三届中国研究生数学建模竞赛（华为杯）· 国家二等奖**（`2026`）
- 第十五届蓝桥杯软件赛 · **省部级二等奖**（`2024.05`）
- 第十二届湖北省大学生数学竞赛 · **省部级三等奖**（`2023.10`）
- 优秀学生奖学金一等奖 ×2 · 校级三好学生 ×2

---

## 06 / 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,linux,bash,git,mysql,redis,fastapi,docker&perline=9" alt="Tech Stack Icons" />
</p>

| 领域 | 常用技术与工具 |
| :--- | :--- |
| 🧬 **大模型训练与对齐** | `Transformer` · `Instruction Tuning` · `SFT` · `LoRA` · `DPO / ORPO` · `GRPO` · `LLaMA-Factory` · `Qwen / LLaMA` |
| ⚡ **推理与工程** | `vLLM` · `Tensor Parallelism` · `KV Cache` · `Continuous Batching` · `量化 / 显存管理` · `DeepSpeed` · `CUDA / NCCL` |
| 🔍 **RAG 与检索** | `Embedding` · `BM25` · `RRF` · `Reranker` · `HyDE` · `ChromaDB` · `Milvus` · `Neo4j` · `LangChain` · `Dify` |
| 🛠️ **语言与开发** | `Python` · `PyTorch` · `Transformers` · `FastAPI` · `Gradio` · `MySQL` · `Redis` · `Linux` · `Codex / Claude Code` |

---

## 07 / 链接

[GitHub @zhangqiaoer](https://github.com/zhangqiaoer) · [Email](mailto:zhangqiao5e5e@gmail.com) · [semantic-graph-query](https://github.com/zhangqiaoer/semantic-graph-query) · [PDP](https://github.com/zhangqiaoer/PDP) · [Text-to-ICD](https://github.com/zhangqiaoer/Text-to-ICD)
