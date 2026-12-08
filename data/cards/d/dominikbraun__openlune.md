# dominikbraun/openlune

⭐ 57 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/dominikbraun/openlune) · [官网](https://openlune.io) · 个人维护

**用声明式清单为多个 AI 客户端统一配置指令、Agent、技能与 MCP**

OpenLune 是一款 CLI 工具：用户在一个 manifest.yaml 中声明 instructions、agents、skills 与 MCP servers，然后对支持的客户端（Claude Code、Copilot、Grok Build、Codex、Antigravity）执行 plan/apply 流程，生成各厂商专属的指令文件、Agent 定义与技能，并下载安装 MCP 服务器及其运行时。凭证存于 OS credential store，变更需经用户审批后生效。通过安装脚本或 GitHub 二进制分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 manifest 声明 AI 开发环境，多客户端复用
- 自动安装 MCP 服务器及其运行时并配置客户端
- 凭证存于 OS credential store，不写入清单或生成配置
- plan 预览变更、apply 前需确认

## 适用场景

- 团队统一维护 AI 编码工具的指令与 Agent 配置
- 为不同 AI 客户端一次声明、多端生效
- 批量安装并配置 MCP 服务器及其运行时

## 场景标签

 · 领域:开发工具/AI 工作流配置

## 证据(README 行号)

> L5: Declare your instructions, agents, skills, and MCP servers in one manifest. OpenLune sets them up in the AI client o
> L11: - **Shared manifest:** One declarative file defines your AI setup, and developers apply it to their preferred clien

## 星数曲线

```mermaid
xychart-beta
    title "dominikbraun/openlune 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 62
    line [4, 33, 44, 57, 57]
```

2026-12-03 4 → 2026-12-08 57（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e1f3e1c8dcba` · [字段定义](../../DATASET.md)*
