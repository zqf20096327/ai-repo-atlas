# maziyarpanahi/openmed

⭐ 6,306 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/maziyarpanahi/openmed) · [官网](https://openmed.life/) · 个人维护 · 中文 README

**本地优先医疗 AI SDK：临床 NER 与 PII 去标识**

面向医疗文本的本地优先 SDK：对临床文本做医学命名实体识别（疾病、药物、解剖、基因、PII 等）与去标识处理，覆盖 2,266 条模型清单条目、35 种语言的模型 PII 识别。运行时跨 Python、Apple MLX/Swift（OpenMedKit）、Android ONNX Runtime Mobile 与浏览器 Transformers.js，提供 REST 服务、批处理、MCP server 与 Agent Skills 安装器。核心运行时在模型工件就绪后本地处理；下载与远程适配器路径可用网络。SDK 为 Apache-2.0，模型与数据集许可各异，README 明示使用 SDK 不等于 HIPAA 合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,266 条模型清单与 35 种语言的模型 PII 识别
- 多端运行时：Python、MLX/Swift、Android ONNX、浏览器 Transformers.js
- REST 服务端点（/analyze、/pii/deidentify 等）与批处理接口
- MCP server 与跨客户端 Agent Skills（Claude Code/Codex/OpenCode）

## 适用场景

- 在本地硬件上对临床笔记做医学实体抽取
- 对含 PII 的患者文本做去标识与混淆替换
- 在 Android 或浏览器端离线运行 PII 检测模型

## 场景标签

 · 领域:医疗/临床 NLP

## 证据(README 行号)

> L5:  Turn clinical text into structured, de-identified insight on hardware you control.
> L204: Rendered result: a local clinical-text pipeline that returns medical entities,
> L344: A curated registry of specialized medical NER models; browse the full catalog.

## 星数曲线

```mermaid
xychart-beta
    title "maziyarpanahi/openmed 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5793 --> 6352
    line [5839, 5847, 5849, 5856, 5861, 5862, 5868, 5887, 5892, 5897, 5901, 5899, 6018, 6141, 6195, 6207, 6223, 6231, 6242, 6245, 6259, 6266, 6276, 6289, 6301, 6304, 6306]
```

2026-11-25 5,839 → 2026-12-24 6,306（+467）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `885b72d99ba0` · [字段定义](../../DATASET.md)*
