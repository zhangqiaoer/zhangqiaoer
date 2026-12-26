<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yuan Zhang — LLM post-training, knowledge transfer and efficient inference" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <b>张媛 · Yuan Zhang</b> &nbsp; · &nbsp; M.S. @ CCNU &nbsp; · &nbsp; Algorithm Intern @ PKU-WIAI (2026)
</p>
<p align="center">
  <a href="#current-focus">Current Focus</a> &nbsp; · &nbsp;
  <a href="#selected-projects">Projects</a> &nbsp; · &nbsp;
  <a href="#experience--honors">Experience</a> &nbsp; · &nbsp;
  <a href="mailto:zhangqiao5e5e@gmail.com">Contact</a>
</p>

I work on **LLM post-training, knowledge distillation and reliable inference systems**, with research in incomplete multimodal learning and hands-on experience in distributed model training and serving.

我关注如何提取、构造与利用有效的训练监督信号，以及如何将模型训练、评估与推理服务连接成可验证的闭环。

## Current Focus

**Speculative Decoding & On-Policy Distillation** · [AIHT 2027 / 课题 1.2](https://yinchao-ms-aiht2027.ms.show/1.2.html)

面向投机解码在线蒸馏，探索目标模型拒绝状态的提取、对齐与复用：

- **State extraction** — 分离接受前缀、首个拒绝位置及未采用后缀，明确 token 与隐藏状态的对应关系。
- **Distillation** — 研究验证反馈如何形成草稿模型的监督信号；已开展独立的受控合成基准机制验证，真实 vLLM 与 Speculators 接入尚待完成。
- **Evaluation** — 计划建立可复现的参数更新、接受率、延迟及状态导出开销评测。

## Selected Projects

<table>
<tr>
<td width="50%" valign="top">
<h3>BW-Med · LLM Post-Training</h3>
<p><code>SFT</code> <code>DPO</code> <code>ORPO</code> <code>vLLM</code></p>
<p>基于 Qwen3.8-27B 构建医疗领域后训练、权重合并和四卡 A100 张量并行推理链路。</p>
<p><b>71.9% → 77.5%</b> 主要诊断准确率（SFT vs ORPO，同一批 757 条测试样本）；全部诊断任务差异较小。</p>
<p>PKU-WIAI · 实习项目</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/PDP">PDP · Knowledge Distillation</a></h3>
<p><code>PyTorch</code> <code>Prompt Tuning</code> <code>Teacher–Student</code></p>
<p>面向缺失模态情感分析，通过提示引导表征恢复与样本级、邻域级蒸馏实现跨模态知识迁移。</p>
<p><b>87.17% Acc-2 / 87.12% F1</b>（CMU-MOSI，仅文本，多种子均值）；DP 基线 Acc-2 86.73%。</p>
<p>Research implementation</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/Emotion-LLaMA-mainqwen1.5b">Emotion-RL · Multimodal Post-Training</a></h3>
<p><code>Transformers</code> <code>LoRA</code> <code>GRPO</code></p>
<p>结合多模态输入与结构化推理，构建 SFT 冷启动、任务/语义/格式奖励及强化学习训练路线。</p>
<p><b>3 training entry points</b> — GRPO、带参考模型的 GRPO、SDPO；独立测试候选评分与策略目标。</p>
<p>Research implementation</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/zhangqiaoer/semantic-graph-query">Geo-GraphQA · Semantic Graph Query</a></h3>
<p><code>Neo4j</code> <code>GraphRAG</code> <code>Retrieval</code></p>
<p>从自由生成 Cypher 转向图谱实体链接、参数化只读查询与受控多跳证据检索。</p>
<p><b>8.48 s → 4.76 s</b> 平均响应耗时（同批 110 题对照，−43.9%）；P95 降至 7.07 s。</p>
<p><a href="https://github.com/zhangqiaoer/Text-to-cypher">Text-to-Cypher baseline →</a></p>
</td>
</tr>
</table>

### Engineering

| Project | Contribution |
| :--- | :--- |
| [Text-to-ICD](https://github.com/zhangqiaoer/Text-to-ICD) | 临床编码检索 · BM25 / 向量融合 · 受限选码 · 49,389 条编码记录 |
| [MedicalQuality](https://github.com/zhangqiaoer/MedicalQuality) | 病历证据链质控 · 15 类病历区块 · 规则和模型协同核验 |
| Clinical Data Pipeline | 异步大模型批处理 · 断点续跑 · 117,251 条记录中 113,094 条（96.5%）通过程序检查，非人工医学质量验收 |
| Document Intelligence | 多级文档切分 · 混合检索 · HyDE · 流式问答与写作辅助 |

## Experience & Honors

- **华中师范大学 · 计算机科学与技术硕士**（2025.09–2028.06）
- **北京大学武汉人工智能研究院 · 大模型算法实习生**（2026.07–2026.12）
- **湖北大学 · 信息安全学士**（2021.09–2025.06），专业排名 2/100
- **华为杯中国研究生数学建模竞赛国家二等奖** · 蓝桥杯软件赛省二等奖 · 湖北省大学生数学竞赛省三等奖

## Technical Stack

| Training & Alignment | Inference & Systems | Retrieval & Engineering |
| :--- | :--- | :--- |
| PyTorch · Transformers · LLaMA-Factory · DeepSpeed · LoRA · GRPO | vLLM · CUDA / NCCL · Tensor Parallelism · Benchmarking | Python · FastAPI · Docker · Neo4j · Milvus · ChromaDB |

---

<p align="center"><a href="https://github.com/zhangqiaoer?tab=repositories">All repositories</a> &nbsp; · &nbsp; <a href="mailto:zhangqiao5e5e@gmail.com">Get in touch</a></p>
