# maziyarpanahi/openmed

⭐ 6,356 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/maziyarpanahi/openmed) · [官网](https://openmed.life/) · 个人维护

**本地医疗文本 AI：临床实体识别与 PII 脱敏**

OpenMed 是一个本地优先的医疗健康 AI SDK：在本地硬件上对临床文本执行医学命名实体识别与 PII 检测/脱敏，支持面向 HIPAA Safe Harbor 的 18 类标识符处理。提供 Python 包、REST 服务、批处理、MLX/Swift（iOS）、Android/ONNX Runtime Mobile 与浏览器 Transformers.js 多端运行时，附带 2,266 个模型目录条目、Agent Skills 安装脚本与 MCP server。SDK 源码采用 Apache-2.0 许可，模型与数据集条款各异，使用 SDK 本身不构成 HIPAA 合规。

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

- Python、MLX/Swift、Android/ONNX、浏览器 Transformers.js 多端本地运行时
- PII 检测与脱敏支持 HIPAA/GDPR/research 策略配置与签名审计报告
- 提供 REST 服务端点、批处理与 MCP server/工具注册表接口
- 2,266 个模型目录条目，35 种模型支持的 PII 语言

## 适用场景

- 在本地硬件上对临床病历做实体抽取（疾病/药物/基因等）
- 按 HIPAA 标识符类别对临床文档做 PII 脱敏
- 在 iOS/Android 应用中集成本地医疗文本处理
- 通过 REST 服务或批处理接入现有临床文本工作流

## 场景标签

 · 领域:医疗健康/NLP

## 证据(README 行号)

> L5:  Turn clinical text into structured, de-identified insight on hardware you control.
> L97: - **Supported execution paths**: CPU, CUDA, MLX, mobile, service, and browser adapters vary by environment and arti

## 星数曲线

```mermaid
xychart-beta
    title "maziyarpanahi/openmed 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5846 --> 6402
    line [5892, 5897, 5901, 5899, 6018, 6141, 6195, 6207, 6223, 6231, 6242, 6245, 6259, 6266, 6276, 6289, 6301, 6304, 6306, 6311, 6313, 6316, 6323, 6331, 6354, 6356, 6356]
```

2026-12-04 5,892 → 2027-01-02 6,356（+464）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f0edd011bccc` · [字段定义](../../DATASET.md)*
