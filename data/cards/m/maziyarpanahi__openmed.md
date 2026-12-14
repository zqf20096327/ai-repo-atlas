# maziyarpanahi/openmed

⭐ 6,231 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/maziyarpanahi/openmed) · [官网](https://openmed.life/) · 个人维护

**医疗机构的本地临床文本 NER 与 PII 去标识 SDK**

OpenMed 提供本地优先的医疗文本处理 SDK：核心运行时在模型工件就绪后于本地执行临床命名实体识别（疾病、药物、解剖、基因等实体类型）与 PII 检测/去标识，可对齐 HIPAA 18 类标识符策略。提供 Python、Swift/OpenMedKit（Apple MLX）、Android/Kotlin（ONNX Runtime Mobile）、浏览器（Transformers.js）四类运行面，以及 REST 服务、批处理、MCP server 与 CLI。模型目录含 2,266 条目、35 种 PII 语言；SDK 以 Apache-2.0 发布，模型与数据集许可各自不同，README 明确使用 SDK 本身不构成 HIPAA 合规。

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

- 临床 NER 与 PII 去标识的本地运行时，数据不经云 API
- Python/MLX/Android ONNX/浏览器 Transformers.js 多端运行面
- 2,266 条模型目录条目、35 种模型支持的 PII 语言
- REST 服务与 /analyze、/pii/extract、/pii/deidentify 端点

## 适用场景

- 出院小结等临床文本的本地去标识与实体抽取
- 移动端 OCR 后接 PII 涂改与 token 分类推理
- 为 Claude Code/Codex 类编码 agent 安装医疗流程技能
- 离线/air-gapped 环境下从本地目录加载模型推理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Turn clinical text into structured, de-identified insight on hardware you control.
> L90: |Core runtime|Processes locally after required artifacts are available|
> L204: Rendered result: a local clinical-text pipeline that returns medical entities,

## 星数曲线

```mermaid
xychart-beta
    title "maziyarpanahi/openmed 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 5766 --> 6264
    line [5807, 5812, 5818, 5823, 5828, 5831, 5832, 5834, 5839, 5847, 5849, 5856, 5861, 5862, 5868, 5887, 5892, 5897, 5901, 5899, 6018, 6141, 6195, 6207, 6223]
```

2026-11-15 5,807 → 2026-12-14 6,223（+416）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `3bc7da85aa39` · [字段定义](../../DATASET.md)*
