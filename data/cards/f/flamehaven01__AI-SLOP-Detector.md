# flamehaven01/AI-SLOP-Detector

⭐ 136 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空壳实现的本地静态分析工具**

面向 Python、JS/TS、Go、Rust 的确定性静态分析器，通过 AST/正则/词法扫描检测空函数、吞错、假文档、残留调试宏等 57 条规则，并为文件输出 0-100 缺陷分。面向开发者与 AI agent：提供 CLI、VS Code 扩展、CI 门禁（soft/hard/quarantine 模式）、pre-commit，以及面向 agent 的工单格式（SHA-256 绑定文件、ACK/REJECT 响应格式）和 snapshot/prove 修复核验回执；还提供 MCP server。全程本地运行，无需 API key、模型下载或网络调用，不判断代码由人还是 AI 编写。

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

- 57 条规则覆盖 4 种语言，Python 基于 AST（39 条）
- snapshot/prove 机制区分真修复、抑制注释与删除函数
- AI 工单绑定文件 SHA-256，禁止用抑制注释消除警告
- CLI、VS Code 扩展、CI 门禁、MCP server 多形态交付

## 适用场景

- 在 CI 中设置门禁拦截含空壳实现的合并
- 为 AI agent 生成修复工单并用 prove 核验结果
- 本地扫描代码库中吞错、stub、todo!() 等结构性问题

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8: Local, deterministic static analysis for Python, JavaScript/TypeScript, Go and Rust,
> L10:  No API key. No model download. No network calls during analysis.
> L43: tell whether a person or an AI wrote the code; it reports what is in the code.

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 120 --> 137
    line [121, 123, 124, 126, 127, 129, 130, 131, 132, 133, 134, 136, 135, 136, 136]
```

2026-11-21 121 → 2026-12-20 136（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `95c246eb8b1f` · [字段定义](../../DATASET.md)*
