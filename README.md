<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yuan Zhang — AI Research &amp; Engineering, animated latent space" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center"><strong>张媛 · Yuan Zhang</strong> &nbsp;·&nbsp; M.S. @ CCNU &nbsp;·&nbsp; Algorithm Intern @ PKU-WIAI (2026)</p>
<p align="center"><a href="#research-focus">Research</a> &nbsp;·&nbsp; <a href="#selected-projects">Projects</a> &nbsp;·&nbsp; <a href="#experience--honors">Experience</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Contact</a></p>

I work at the intersection of **model learning and efficient AI systems**, with experience in teacher–student distillation, multimodal post-training, distributed training and LLM serving.

## Research Focus

- **Knowledge Distillation & Representation Learning** — 中间表征提取、教师—学生对齐、部分可观测状态建模与蒸馏目标设计。
- **LLM Post-Training & Policy Optimization** — 监督冷启动、在线候选采样、奖励反馈、策略优化与自蒸馏。
- **Efficient Inference & AI Systems** — vLLM 分布式推理、张量并行、KV Cache 与请求调度机制，关注延迟、吞吐与 GPU 资源效率。

> **Current exploration · [AIHT 2027 / 课题 1.2](https://yinchao-ms-aiht2027.ms.show/1.2.html)**  
> Speculative Decoding & On-Policy Distillation — 面向拒绝状态的提取、token/state 对齐与教师验证反馈利用；研究可核验的 vLLM 状态导出、Speculators 训练接口，以及接受率、平均接受长度与推理开销之间的关系。

## Selected Projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/PDP">PDP · Knowledge Distillation</a></h3>
<code>Teacher–Student</code> <code>Representation Alignment</code> <code>PyTorch</code>
<p>以不完整多模态输入为研究场景，构建提示引导的表征恢复、教师—学生蒸馏和样本级、邻域级对齐机制。将状态结构、校验与蒸馏目标解耦，并开展独立的拒绝状态受控机制基准实验（合成数据）。</p>
<p><strong>87.17% Acc-2 / 87.12% F1</strong>（CMU-MOSI，仅文本，多种子均值；DP 基线 Acc-2 86.73%）</p>
</td>
<td width="50%" valign="top">
<h3>BW-Med · Distributed LLM &amp; Inference</h3>
<code>LoRA</code> <code>DPO / ORPO</code> <code>vLLM</code> <code>TP=4</code>
<p>构建 27B 级模型从领域后训练、权重合并到多 GPU 推理服务的完整链路，基于 4 × A100 80GB 实现张量并行部署。推理优化关注 KV Cache 内存管理、Continuous Batching、Prefill/Decode 调度及 TTFT / TPOT 性能测量。</p>
<p><strong>71.9% → 77.5%</strong> 主诊断准确率（SFT vs ORPO，同批 757 条测试样本；全部诊断任务差异较小）</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b">Emotion-RL · Policy Optimization</a></h3>
<code>SFT</code> <code>GRPO</code> <code>SDPO</code> <code>Transformers</code>
<p>围绕多模态表征与结构化推理，构建 SFT 冷启动、候选生成、任务/语义/格式奖励及策略更新的后训练闭环，开展参考策略约束与自蒸馏研究。</p>
<p><strong>3 training entry points</strong> — GRPO、带参考模型的 GRPO、SDPO；独立测试候选评分与策略目标。</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/semantic-graph-query">Geo-GraphQA · System Optimization</a></h3>
<code>GraphRAG</code> <code>Reranking</code> <code>Neo4j</code> <code>Profiling</code>
<p>将自由生成 Cypher 的链路重构为实体锚定、参数化只读查询、受控二跳展开和证据重排；通过结构化请求日志与阶段耗时分析定位检索瓶颈。</p>
<p><strong>8.48 s → 4.76 s</strong> 平均响应耗时（同批 110 题，−43.9%）；P95 降至 7.07 s。</p>
<p><a href="https://github.com/zhangqiaoer/Text-to-cypher">Text-to-Cypher baseline →</a></p>
</td>
</tr>
</table>

### Applied AI Systems

| Project | Technical contribution |
| :-- | :-- |
| [Text-to-ICD](https://github.com/zhangqiaoer/Text-to-ICD) | 规则优先、混合检索重排、受限 LLM 选码与证据核验 · 49,389 条编码记录 |
| [MedicalQuality](https://github.com/zhangqiaoer/MedicalQuality) | 结构化输出、分批并行模型评估、原文证据定位与确定性校验 · 15 类病历区块 |
| Clinical Data Pipeline | 异步并发大模型数据处理、断点续跑、程序化质量门控 · 117,251 条中 113,094 条（96.5%）通过程序检查，非人工医学质量验收 |
| Document Intelligence | 多级文档解析、混合检索、HyDE、流式生成与写作辅助 |

## Experience & Honors

- **华中师范大学 · 计算机科学与技术硕士**（2025.09–2028.06）
- **北京大学武汉人工智能研究院 · 大模型算法实习生**（2026.07–2026.12）
- **湖北大学 · 信息安全学士**（2021.09–2025.06），专业排名 2/100
- 华为杯中国研究生数学建模竞赛国家二等奖 · 蓝桥杯软件赛省二等奖 · 湖北省大学生数学竞赛省三等奖

## Technical Stack

| Model Learning | Inference & Systems | Retrieval & Engineering |
| :-- | :-- | :-- |
| PyTorch · Transformers · LLaMA-Factory · DeepSpeed · LoRA · GRPO | vLLM · CUDA / NCCL · Tensor Parallelism · Benchmarking | Python · FastAPI · Docker · Neo4j · Milvus · ChromaDB |

---
<p align="center"><a href="https://github.com/zhangqiaoer?tab=repositories">All repositories</a> &nbsp;·&nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Get in touch</a></p>
