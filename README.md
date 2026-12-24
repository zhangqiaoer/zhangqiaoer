<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="张媛 · Yuan Zhang — LLM Post-Training, Distillation & Inference" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/CCNU-M.S.%20in%20Computer%20Science-4F46E5?style=flat-square" alt="CCNU · M.S. in Computer Science" />
  <img src="https://img.shields.io/badge/Huawei%20Cup-National%202nd%20Prize-B45309?style=flat-square" alt="华为杯研究生数学建模竞赛国家二等奖" />
  <a href="mailto:zhangqiao5e5e@gmail.com"><img src="https://img.shields.io/badge/Contact-Email-0D9488?style=flat-square" alt="Email" /></a>
</p>

<p align="center">
  <a href="#01--核心结果">核心结果</a> &nbsp;·&nbsp;
  <a href="#02--研究关注">研究关注</a> &nbsp;·&nbsp;
  <a href="#03--代表项目">代表项目</a> &nbsp;·&nbsp;
  <a href="#04--经历与荣誉">经历与荣誉</a> &nbsp;·&nbsp;
  <a href="#05--技术栈">技术栈</a>
</p>

**张媛（Yuan Zhang）** · 华中师范大学计算机科学与技术硕士在读 · 曾在北京大学武汉人工智能研究院实习。

主要做 **大模型后训练与知识蒸馏**，也关注 **vLLM 推理服务和可复现评测**。研究项目从缺失模态的表征恢复出发，工程项目则覆盖模型对齐、批处理和检索系统。

## 01 / 核心结果

| 方向 | 测试条件 | 结果 |
| :--- | :--- | :--- |
| **缺失模态蒸馏** | PDP · CMU-MOSI 仅文本 · 多种子均值 | 二分类准确率 **87.17%**（DP 基线 86.73%，**+0.44 个百分点**） |
| **拒绝状态蒸馏验证** | CPU 合成基准 · 玩具模型 · 5 个种子 | 蒸馏损失 **0.1078 → 0.0156（−85.5%）**；导出与校验 **0.549 ms/状态** |
| **模型对齐取舍** | BW-Med · 445 例测试 · 两种数据配比 | 诊断 F1 / 身份召回分别为 **0.5580 / 93.75%** 与 **0.8382 / 72.92%** |
| **图谱检索优化** | Geo-GraphQA · Neo4j · 110 题同批对照 | 平均耗时 **8.48 → 4.76 s（−43.9%）**；P95 **15.29 → 7.07 s（−53.8%）** |
| **异步批处理** | 117,251 条记录 · 64 条同批并发压测定档 | 20 路 **15.98 条/分钟**；最终 **113,094 条（96.5%）通过程序检查** |

## 02 / 研究关注

我关注**输入信息不完整时，模型如何恢复表征并保持预测能力**，以及如何用对照实验衡量后训练的收益和推理成本。

- **缺失模态与知识蒸馏：**在 PDP 中，用可学习提示恢复缺失模态的表征，并以完整模态教师指导学生模型；结合不同缺失模式和消融实验评估效果。
- **多模态后训练：**在 Emotion-RL 中探索 SFT 冷启动与 GRPO 后训练，研究任务奖励和格式约束对生成结果的影响。
- **高效推理与评测：**关注投机解码等推理优化方法，分别评估输出质量、端到端延迟和额外开销，区分组件验证与真实服务表现。

## 03 / 代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zhangqiaoer/PDP">PDP</a></h3>
      <p><strong>缺失模态恢复与教师–学生蒸馏</strong><br />
      <code>PyTorch</code> · <code>Prompt Tuning</code> · <code>SCD / NCD</code></p>
      <p>以完整模态教师监督缺失模态学生，分别对齐样本表征和样本间相似度结构。提供缺失模式评测、消融实验与拒绝状态合成基准。</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b">Emotion-RL</a></h3>
      <p><strong>多模态情感理解后训练</strong><br />
      <code>Qwen</code> · <code>LoRA</code> · <code>SFT / GRPO</code></p>
      <p>基于 Emotion-LLaMA 和 MiniGPT 系列代码开展研究，组织监督冷启动、候选采样、任务与格式奖励、策略更新和评测。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zhangqiaoer/semantic-graph-query">Semantic Graph Query</a></h3>
      <p><strong>实体锚定的知识图谱检索</strong><br />
      <code>Neo4j</code> · <code>BGE-M3</code> · <code>Cross-Encoder</code></p>
      <p>LLM 只抽取实体与关系提及；后端执行固定、只读的参数化查询，最多受控展开一次，并对图事实粗排、精排。</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zhangqiaoer/Text-to-ICD">Text-to-ICD</a></h3>
      <p><strong>临床编码辅助检索</strong><br />
      <code>BM25</code> · <code>Milvus</code> · <code>RRF</code> · <code>Rerank</code></p>
      <p>标准名走规则直通，复杂表述走混合召回和受限选码；原文证据不足时标记为人工复核。仓库文档记录 <strong>208 项</strong>回归用例。</p>
    </td>
  </tr>
</table>

**更多公开项目：** [MedicalQuality](https://github.com/zhangqiaoer/MedicalQuality) · 临床证据链辅助质控，含确定性规则和原文引用核验；[Text-to-cypher](https://github.com/zhangqiaoer/Text-to-cypher) · 与固定查询方案互补，采用 Schema 约束生成和执行前只读校验。

## 04 / 经历与荣誉

- **北京大学武汉人工智能研究院 · 大模型算法实习生**（2026.07–2026.12）：参与 BW-Med 的 SFT/LoRA、DPO/ORPO 对照与数据配比实验，完成权重合并、`vLLM` 多卡张量并行联调和 NCCL/CUDA 排障；在批处理项目中用同批压测确定并发档位，避免为约 1.8% 的吞吐提升承担额外超时。
- **华中师范大学 · 计算机科学与技术硕士**（2025.09–2028.06，保研）：论文 *Prompt the Missing: Distilled Prompt Tuning for Incomplete Multimodal Sentiment Analysis*，ESWA 在投。
- **湖北大学 · 信息安全学士**（2021.09–2025.06）：专业排名 **2/100**。
- **第二十三届中国研究生数学建模竞赛（华为杯）国家二等奖**；蓝桥杯软件赛省部级二等奖；湖北省大学生数学竞赛省部级三等奖。

## 05 / 技术栈

| 方向 | 工具与方法 |
| :--- | :--- |
| 后训练与蒸馏 | `PyTorch` · `Transformers` · `Qwen` · `LLaMA-Factory` · `SFT / LoRA` · `DPO / ORPO` · `GRPO` |
| 推理与评测 | `vLLM` · `Tensor Parallelism` · `CUDA / NCCL` · 异步批处理 · 对照评测 |
| 检索与服务 | `Neo4j` · `Milvus` · `ChromaDB` · `BM25 / RRF` · `Reranker` · `FastAPI` · `Docker` |

[查看全部仓库](https://github.com/zhangqiaoer?tab=repositories) · [邮件联系](mailto:zhangqiao5e5e@gmail.com)
