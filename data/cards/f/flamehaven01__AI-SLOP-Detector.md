# flamehaven01/AI-SLOP-Detector

⭐ 138 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空壳函数与虚假文档的静态分析器**

面向 Python、JS/TS、Go、Rust 的本地静态分析工具，读取代码而不运行，报告空函数、吞错误、未用参数、虚假文档等 57 条规则的告警，并给每个文件 0-100 分。分析不调用模型、不需要 API key、无网络请求，同一输入输出字节级相同的 JSON。面向开发者与 AI agent：提供终端/HTML/PDF 报告、CI 门禁（soft/hard 模式）、VS Code 插件，以及带 SHA-256 绑定与 snapshot/prove 回执的 AI 工单流程，人工最终复核。JS/TS 空壳审查为实验性可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 条规则覆盖 Python(39)/JS/TS(8)/Go(6)/Rust(4)，本地确定性输出
- snapshot/prove 回执区分真修复与压制/删除函数等虚假消除
- 面向 agent 的 AI 工单（ai-md 格式，SHA-256 绑定文件字节）与 MCP server
- 提供 VS Code 插件与 GitHub Actions CI 门禁

## 适用场景

- 在 CI 中拦截含空壳函数的 AI 生成代码合入
- 审计 AI agent 修改代码后告警是否真被修复
- review 时按工单逐项核对 agent 的修复声明

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L10:  No API key. No model download. No network calls during analysis.
> L42: and gives every file a 0-100 score (higher = more warning signs). It does not
> L49: - **Local only**: no API key, no model download, no network call during a scan

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 122 --> 138
    line [123, 124, 126, 127, 129, 130, 131, 132, 133, 134, 136, 135, 136, 137, 137]
```

2026-11-25 123 → 2026-12-24 137（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `946c122b946b` · [字段定义](../../DATASET.md)*
