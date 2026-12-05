# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**AI agent 代码可靠性静态扫描器：本地定位并修复失败缺口**

Trustabl 开源的确定性静态分析工具，在代码进入生产前扫描 agent 仓库中的可靠性缺口：模糊的工具描述、缺失的超时与重试、未类型化参数、缺失 guardrails、超出声明的工具授权等，并以补丁形式直接写入源码。扫描完全本地运行，无需云服务、账号、上传代码或 LLM；应用修复则使用用户自己的 Anthropic/OpenAI/Google key。检测规则从独立 git 仓库拉取并缓存，与二进制发布解耦。提供 CLI、MCP server、编辑器与 CI 集成，输出 human/JSON/SARIF 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 450+ 检测规则覆盖 9 个 SDK、7 种语言、6 个检测范围
- 扫描本地确定性运行，无云服务、无账号、无 LLM 参与
- 发现即附带修复，trustabl enrich --apply 直接写回源码
- 规则从独立 git 仓库动态解析并本地缓存，与二进制发布解耦

## 适用场景

- agent 上线前扫描工具描述、超时、guardrails 等可靠性缺口
- 在 CI 流水线中以严重级别阈值作为构建门禁
- 审计 Claude Code 子代理与技能文件的工具授权
- 为多 SDK 混合仓库按 agent 分别做可靠性检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L88: **Scanning runs entirely on your machine.** No cloud scanner, no account, no
> L99: CI-friendly exit codes · also runs as a local stdio MCP server (`trustabl mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-05"]
    y-axis "stars" 78 --> 96
    line [82, 79, 87, 88, 89, 90, 95, 94, 94]
```

2026-11-02 82 → 2026-12-05 94（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `39737692ecf5` · [字段定义](../../DATASET.md)*
