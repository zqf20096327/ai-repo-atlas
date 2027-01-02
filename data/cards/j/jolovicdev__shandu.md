# jolovicdev/shandu

⭐ 27 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jolovicdev/shandu) · [官网](https://shandu.app) · 个人维护

**本地运行的深度研究 agent：分解问题、检索网络与学术源并审计引用**

基于 Pydantic AI 的命令行与 Web GUI 研究工具：将问题拆为 3-8 个子问题，并行检索网页、arXiv、OpenAlex、PubMed 并读取整页与 PDF，按来源类型分类打分，报告长度随证据量自适应，写后逐句核对引用并移除无支撑标注。流程分为规划、检索、验证、写作、审计五个显式阶段，附确定性 Python 检查。支持 LiteLLM 生态的多家模型供应商与本地模型，提供运行存储、恢复、成本上限等选项。需 Python 3.12+，默认模型需 DeepSeek API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写后引用审计：逐句对照证据文本，剥离无支撑引用并标记 unverified
- 子问题并行检索网页与 arXiv/OpenAlex/PubMed，整页读取而非仅摘要
- 任意 Pydantic AI 支持的模型，含 OpenAI/Anthropic/DeepSeek/Ollama 等
- CLI 与 Gradio Web GUI 双界面，支持暂停恢复与运行存储

## 适用场景

- 为技术问题生成长度与证据量匹配的带引用研究报告
- 检索学术论文并核验每条引用是否有原文支撑
- 在预算与日期/域名过滤约束下做多来源调研

## 场景标签

`科研工具` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Local deep research agent for the terminal and browser. Give it a question and it breaks it into sub-questions, sear
> L9: Runs on your machine, built on Pydantic AI, with any model it supports: OpenAI, Anthropic, Google, DeepSeek, Mistral
> L54: Most research tools either dump raw search snippets into one prompt or force every question into the same 3,000-wor

## 星数曲线

```mermaid
xychart-beta
    title "jolovicdev/shandu 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-03 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `324b65c43c44` · [字段定义](../../DATASET.md)*
