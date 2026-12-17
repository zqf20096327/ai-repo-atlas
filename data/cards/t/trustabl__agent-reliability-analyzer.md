# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**给 AI agent 开发者的本地静态扫描器：定位并修复可靠性缺陷**

以 CLI 形式分发的确定性静态分析工具，扫描 agent 代码库中会导致生产故障的缺口：工具描述含糊、缺少重试与超时处理、参数未标注类型、缺 guardrails、工具权限超出声明等，并通过 enrich --apply 将修复写回源码。扫描在本地运行，不需要网络、密钥或 LLM；应用修复则使用用户自己的 Anthropic/OpenAI/Google key。规则从独立 git 仓库动态解析并本地缓存，二进制不带内嵌规则。支持 9 个 SDK、7 种语言、6 个检测范围，输出 human/JSON/SARIF，CI 退出码可作为流水线门禁。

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

- 470+ 规则、9 SDK、7 语言、6 检测范围（tool/agent/subagent/skill/slash_command/repo）
- 扫描完全本地运行：无云端、无账号、无代码上传、不调用 LLM
- 每条发现附带修复，trustabl enrich --apply 可直接写回源码
- CI 友好退出码门禁，支持 Docker/Homebrew/Scoop/二进制等多种分发

## 适用场景

- agent 项目上线前静态扫描可靠性缺口并自动打补丁
- 在 CI 流水线中按严重度阈值拦截不合格的 agent 构建
- 审计 Claude Code 子代理与 SKILL.md 的工具权限授予

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L18: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L20: Deterministic static analysis for agent code, across nine SDKs and seven languages.
> L101: Deepest coverage for **Claude Agent SDK**, **OpenAI Agents SDK**, **Google ADK**,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-17"]
    y-axis "stars" 87 --> 96
    line [88, 89, 90, 95, 94, 94]
```

2026-11-18 88 → 2026-12-17 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ea07eb01b76` · [字段定义](../../DATASET.md)*
