# HITsz-TMG/JevEmbed

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/HITsz-TMG/JevEmbed) · [官网](https://github.com/HITsz-TMG/JevEmbed) · 组织维护 · 中文 README

**给开发者的嵌入模型决策工具箱：选择、打分与基准评测**

围绕嵌入模型的一站式决策工具包，覆盖数据合成、LoRA 微调、推理、基准测试与交互式探索。核心机制是 Choice/Score/Noul 三类结构化决策 API：从命令行、Python API 或本地 HTTP 服务调用多种 Hugging Face 嵌入模型完成决策输出；附带版本化 JSONL 基准模块生成结果对比，基于 167 万条 JevEmbed-Data 微调并发布三个合并权重模型。限制包括本地推理需按模型安装额外 extras，多模态仅限部分模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Choice/Score/Noul 三类决策 API，支持 CLI、Python 与 HTTP 服务调用
- 支持 15 个嵌入/决策模型配置，权重首次推理时自动下载
- 版本化基准模块输出每模型 results.json 与对比 summary.json
- 基于 1,67 万条标注数据的 LoRA 微调管线与数据合成指南

## 适用场景

- 给指定任务挑选嵌入模型并跑基准对比
- 用 JevEmbed-Data 微调自己的嵌入编码器
- 本地起 HTTP 服务为应用提供结构化决策接口
- 在浏览器 Playground 中交互探索模型决策效果

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L21: **One-Stop Decision Toolkit for Embedding Models: data synthesis, fine-tuning, inference, benchmarking, and interac
> L121: Supported models are listed below. Configurations use Hugging Face repository IDs; weights download on first infer

## 星数曲线

```mermaid
xychart-beta
    title "HITsz-TMG/JevEmbed 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 78 --> 84
    line [79, 80, 81, 82, 83, 83]
```

2026-11-18 79 → 2026-12-17 83（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `596359516b30` · [字段定义](../../DATASET.md)*
