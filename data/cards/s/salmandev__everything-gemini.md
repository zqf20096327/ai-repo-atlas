# salmandev/everything-gemini

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/salmandev/everything-gemini) · [官网](https://github.com/salmandev/everything-gemini) · 个人维护

**面向 Gemini 与 Antigravity 的多智能体编排与技能生态工具集**

以 npm 包形式分发的 CLI 工具，围绕 Google Gemini 与 Antigravity 构建智能体配置、子智能体规格与技能集合。提供 6 种安装配置档（core/developer/agency/astryx/shield/full），覆盖子智能体定义、生命周期钩子、MCP 蓝图与安全扫描命令（shield scan/audit）。附带 GitHub Actions composite action 用于 CI 环境中的配置下发。README 以对比表说明其与 Everything Claude Code 在目标平台、上下文协议、子智能体机制等方面的差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种安装配置档按角色划分（开发者/安全/前端/代理机构等）
- 34 个限定作用域的子智能体规格与正式交接协议
- GeminiShield 安全扫描命令（凭据扫描与提示注入检测）
- 官方 GitHub Actions composite action 支持 CI 流水线配置

## 适用场景

- 在 Antigravity/Gemini 环境下按配置档搭建多智能体工程流程
- 在 CI 中自动化部署智能体配置与安全钩子
- 对工作区做凭据泄露与提示注入风险扫描

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Everything Gemini 4.0 ("The Gemini Enterprise OS")** transforms Google Gemini and Antigravity into a fully govern
> L22: 1. 🧭 **Operator Surface**: Universal CLI (`everything-gemini`), interactive guided setup (`everything-gemini setup`
> L69: |**`developer`** *(Recommended)*|Daily Software Engineers|Core + 34 Scoped Subagents (`agents/`), Autonomous Compan

## 星数曲线

```mermaid
xychart-beta
    title "salmandev/everything-gemini 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a0fb94afbbe1` · [字段定义](../../DATASET.md)*
