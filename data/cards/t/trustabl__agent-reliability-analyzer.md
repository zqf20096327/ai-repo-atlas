# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**本地静态扫描 AI agent 代码可靠性缺陷并生成修复**

Trustabl 出品的确定性静态分析扫描器，面向 AI agent 代码库，检测工具描述含糊、缺少超时/重试、参数未标注类型、缺少 guardrails、工具授权越界等可靠性缺口，并可通过 trustabl enrich --apply 将修复直接写入源码。扫描完全本地运行，无需网络、账号或 LLM；应用修复则需用户自备 Anthropic/OpenAI/Google 密钥。以 CLI 为核心，提供 Homebrew、Scoop、Docker、二进制及 CI（GitHub Actions/GitLab/Bitbucket）多种接入方式，覆盖 9 个 SDK、7 种语言、六类检测范围，规则从独立 git 仓库拉取并可离线缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 340+ 检测规则覆盖 9 个 SDK 与 7 种语言，规则从独立仓库动态拉取
- 扫描确定性且完全本地：无云端、无账号、无代码上传、无 LLM
- 每条 finding 附带修复，trustabl enrich --apply 可写入源码
- CI 友好退出码与 SARIF 2.1.0 / JSON / 人类可读输出

## 适用场景

- agent 项目上线前扫描工具授权越界与缺失 guardrails
- 在 CI 流水线中以严重度阈值拦截不可靠的 agent 构建
- 为 agent 仓库生成逐 surface 的可靠性评分与修复补丁

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L20: Deterministic static analysis for agent code, across nine SDKs and seven languages.
> L90: Deepest coverage for **Claude Agent SDK**, **OpenAI Agents SDK**, **Google ADK**,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 78 --> 96
    line [79, 81, 82, 79, 87, 88, 89, 90, 95, 94, 94]
```

2026-10-27 79 → 2026-11-29 94（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c4d05f4209d2` · [字段定义](../../DATASET.md)*
