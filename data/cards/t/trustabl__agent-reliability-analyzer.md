# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**给 AI agent 开发者的本地静态扫描器，找出并修复可靠性缺陷**

以 CLI 形式分发（brew/docker/二进制/npm/PyPI），对 agent 仓库做确定性静态分析：检测模糊的工具描述、缺失的重试与超时、未类型化参数、缺失护栏、超范围工具授权等故障，并可通过 enrich --apply 直接把修复写入源码。扫描完全本地运行，无需账号、网络或 LLM；应用修复则使用用户自己的 Anthropic/OpenAI/Google key。支持 9 个 SDK、7 种语言，输出人类可读/JSON/SARIF 格式，退出码可直接作为 CI 门禁。规则不在二进制内嵌，而是从独立规则仓库拉取并本地缓存。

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

- 确定性静态分析：本地运行，无云扫描、无账号、无代码上传、无 LLM
- 每个 finding 附带修复，trustabl enrich --apply 直接写回源码
- 支持 9 个 SDK、7 种语言、6 个检测范围（tool/agent/subagent/skill/slash_command/repo）
- 规则从独立 git 仓库动态拉取并缓存，与二进制发布解耦

## 适用场景

- agent 项目上线前扫描工具描述、超时、护栏等可靠性缺口
- CI 流水线按严重度阈值拦截不合格的 agent 构建产线
- 在编辑器内编写 agent 代码时实时查看发现项

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L88: **Scanning runs entirely on your machine.** No cloud scanner, no account, no
> L101: Deepest coverage for **Claude Agent SDK**, **OpenAI Agents SDK**, **Google ADK**,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-11"]
    y-axis "stars" 86 --> 96
    line [87, 88, 89, 90, 95, 94, 94]
```

2026-11-12 87 → 2026-12-11 94（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ddb4e171cf5e` · [字段定义](../../DATASET.md)*
