# Sagargupta16/claude-cost-optimizer

⭐ 55 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Sagargupta16/claude-cost-optimizer) · [官网](https://sagargupta.online/claude-cost-optimizer/) · 个人维护

**为 Claude Code 用户审计配置并核算 30 天用量成本**

面向 Claude Code（及 Codex、Grok Build、GitHub Copilot、Gemini CLI 等 agent）的用量成本分析工具集：claude-rate 是单文件 Python 脚本，本地读取项目与 ~/.claude 配置及最近 30 天会话转录，输出 7 类评分（A+ 到 F）、缓存命中率与各模型花费拆分；cost-mode 以插件/skill 形式安装，会话内提示更短回复、更低价模型与 CLI 替代方案。另含带美元上限的预算 hooks、缓存感知计算器、网页版分析器与 12 篇指南。全部本地读取，不联网上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claude-rate 单文件脚本本地评分配置并按转录核算 30 天真实花费
- cost-mode skill 在会话中建议更短回复、/model haiku 等省钱操作
- 预算 hooks 提供美元上限与缓存中断告警
- 三个网页工具：Repo Analyzer、Cost Calculator、Badge Checker

## 适用场景

- 查看自己过去 30 天 Claude Code 会话的花费构成
- 给 Claude Code 配置打分并拿到可粘贴的修复项
- 在 CI 中用 --strict 对配置评分设门槛

## 场景标签

`提示工程` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Or look first, and install nothing.** One command grades your setup, prices your last 30 days of usage and prints
> L99: `--user` and `--usage` grade your user-level setup -- global instructions, skill listing, user MCP servers, user se
> L103: The local rater works on private and uncommitted repos and inspects things the web analyzer can't reach: `settings

## 星数曲线

```mermaid
xychart-beta
    title "Sagargupta16/claude-cost-optimizer 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 55]
```

2026-12-04 49 → 2027-01-02 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ff93ba6dec7f` · [字段定义](../../DATASET.md)*
