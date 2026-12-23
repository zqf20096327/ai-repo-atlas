# maziyarpanahi/openmed

⭐ 6,304 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/maziyarpanahi/openmed) · [官网](https://openmed.life/) · 个人维护 · 中文 README

**本地运行的医疗文本 NER 与 PII 去识别 SDK**

OpenMed 提供 local-first 的临床文本处理 SDK：通过 2,266 个清单条目的医疗 NER 模型目录抽取疾病、药物、基因、解剖等实体，并对 35 种语言执行 HIPAA 对齐的 PII 检测与去识别。运行时覆盖 Python（pip）、Apple MLX/OpenMedKit（Swift）、Android（ONNX Runtime Mobile/Kotlin）与浏览器（Transformers.js/WebGPU），核心推理在本地完成后仅模型下载等路径需要网络。以 Apache-2.0 发布 SDK，模型与数据集许可需使用者自行核验；README 明确 SDK 使用本身不构成 HIPAA 合规，示例中的 NER/NLI 为合成测试替身。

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

- 2,266 个清单条目的医疗 NER 模型目录（疾病/药物/基因/解剖/PII 等）
- 35 种语言的模型驱动 PII 去识别，含 HIPAA/GDPR 策略配置与审计报告
- 多端运行时：Python、MLX/Swift、Android ONNX Runtime Mobile、浏览器 Transformers.js
- 提供 REST 服务、批处理、MCP server、CLI 与跨客户端 Agent Skills 安装

## 适用场景

- 在本地硬件上对临床病历做实体抽取与结构化
- 处理含 PHI 的临床文档前做 PII 去识别与混淆
- 在 iOS/Android/浏览器端离线运行医疗 NER 模型
- 通过编码 agent 的 Skills 生成本地去识别流水线

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  Turn clinical text into structured, de-identified insight on hardware you control.
> L97: - **Supported execution paths**: CPU, CUDA, MLX, mobile, service, and browser adapters vary by environment and arti
> L204: Rendered result: a local clinical-text pipeline that returns medical entities,

## 星数曲线

```mermaid
xychart-beta
    title "maziyarpanahi/openmed 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5787 --> 6351
    line [5834, 5839, 5847, 5849, 5856, 5861, 5862, 5868, 5887, 5892, 5897, 5901, 5899, 6018, 6141, 6195, 6207, 6223, 6231, 6242, 6245, 6259, 6266, 6276, 6289, 6301, 6304]
```

2026-11-24 5,834 → 2026-12-23 6,304（+470）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4f4a0a4a90ad` · [字段定义](../../DATASET.md)*
