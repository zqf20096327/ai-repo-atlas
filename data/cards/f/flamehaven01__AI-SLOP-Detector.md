# flamehaven01/AI-SLOP-Detector

⭐ 139 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成空壳代码的本地静态分析器，并核验修复真实性**

本地运行的静态分析工具，针对看似完成实则空壳的代码（stub、被吞错误、未使用输入、todo 宏）提供三步流程：扫描报告、生成供编码 agent 使用的工单（绑定文件 SHA-256、禁止以抑制注释消警）、用 snapshot/prove 对比修复前后并判定 FIXED_CANDIDATE 或 HOLD。覆盖 Python/JS/TS/Go/Rust 共 57 条规则，确定性输出，无 API key 与网络调用；不判断代码由人还是 AI 所写。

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

- 57 条规则、每文件 0-100 缺陷分，本地确定性输出，无网络调用
- AI 工单绑定文件 SHA-256，禁止抑制注释等伪装修复
- snapshot/prove 对比修复前后，区分真修与隐藏警告
- 终端/HTML/PDF 报告、CI 硬门禁、MCP server 与 Claude Code skill

## 适用场景

- 扫描项目找出看似完成却无实际功能的代码
- 给编码 agent 下发带约束的修复工单并核验其修复
- 在 CI 中设置质量门禁阻止空壳代码合入

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L47: |**1. Find**|Reads the code without running it and reports each spot with the **file, the line, the rule and a fix*
> L62: - **Local only**: no API key, no model download, no network call during a scan
> L63: - **Everywhere you work**: terminal, VS Code, CI gates, pre-commit, AI agents (CLI JSON and a Claude Code skill)

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 123 --> 140
    line [124, 126, 127, 129, 130, 131, 132, 133, 134, 136, 135, 136, 137, 138, 139, 139]
```

2026-12-03 124 → 2027-01-01 139（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `79927c5ae359` · [字段定义](../../DATASET.md)*
