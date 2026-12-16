# maziyarpanahi/openmed

⭐ 6,245 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/maziyarpanahi/openmed) · [官网](https://openmed.life/) · 个人维护 · 中文 README

**面向医疗开发者的本地临床文本 NER 与 PII 去标识 SDK**

本地优先的医疗文本处理 SDK：对临床文本执行医学实体识别（疾病、药物、解剖、基因等）与 PII 检测/去标识化，核心运行时在模型工件就绪后于本地处理，不依赖云 API。提供 2,266 条模型清单条目、35 种语言的 PII 模型支持，运行时覆盖 Python、Swift/MLX（Apple Silicon）、Android/ONNX Runtime Mobile、浏览器 Transformers.js，并有 REST 服务、批处理、MCP server 与 agent skills 安装器。SDK 为 Apache-2.0，模型与数据集条款各异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,266 条模型清单条目，35 种模型支持的 PII 语言
- Python/MLX/Android/浏览器多运行时本地推理
- REST 服务与批处理接口，支持离线加载本地模型目录
- agent skills 安装器兼容 Claude Code、Codex、OpenCode

## 适用场景

- 在受控硬件上对临床笔记做医学实体抽取
- 按 HIPAA 18 类标识符对病历文本去标识化
- 将 ONNX 模型打包到 Android 应用或浏览器中本地推理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Turn clinical text into structured, de-identified insight on hardware you control.
> L204: Rendered result: a local clinical-text pipeline that returns medical entities,
> L96: - **Safe Harbor-aligned configuration**: can target the 18 identifier categories; expert deployment review remains 

## 星数曲线

```mermaid
xychart-beta
    title "maziyarpanahi/openmed 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5769 --> 6285
    line [5812, 5818, 5823, 5828, 5831, 5832, 5834, 5839, 5847, 5849, 5856, 5861, 5862, 5868, 5887, 5892, 5897, 5901, 5899, 6018, 6141, 6195, 6207, 6223, 6231, 6242]
```

2026-11-17 5,812 → 2026-12-16 6,242（+430）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `02e8f79f431a` · [字段定义](../../DATASET.md)*
