# simpletibr/simplicio

⭐ 30 · Python · 推送 2026-11-24 · [GitHub](https://github.com/simpletibr/simplicio) · [官网](https://simpleti.com.br/simplicio) · 组织维护 · 中文 README

**给已有 AI 编码 agent 加速会话、降低成本的本地工具**

Simplicio 是运行在用户本地的单一签名二进制程序，以 STDIO MCP 服务器形式注册到已有的编码 agent（如 Claude Code）中，为其提供仓库地图、有界上下文、结构化编辑与检查等工具。README 用一个小型编码任务给出三组测量（无 Simplicio、3.14.0、3.15.0），中位数耗时 121s→25s、报告成本 $0.0226→$0.0076，并公开了未获胜的场景：峰值内存更高、短脚本更慢、强模型下小页面更慢、样本仅三会话一模型。专有许可，需 Google 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 STDIO MCP 服务器，向已有编码 agent 注册工具
- 提供仓库地图、有界上下文、结构化编辑与检查工具
- 安装器校验 SHA-256 与 Ed25519 签名并自动注册到检测到的 agent
- 公开测量数据与未获胜场景（内存更高、部分任务更慢）

## 适用场景

- 在使用 Claude Code 等编码 agent 时降低单次会话的耗时与成本
- 通过 MCP 为现有编码 agent 增加仓库地图与结构化编辑工具
- 需要本地运行、不替换现有 agent 与模型的工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L57: - **One signed binary** registers itself in your agents and runs on your machine as a local STDIO MCP server.
> L66: MCP is the Model Context Protocol, the way a coding agent calls outside tools. STDIO means the agent launches the p
> L68: It gives your agent tools. A repository map, bounded context, structured edits and checks. The core tools are liste

## 星数曲线

```mermaid
xychart-beta
    title "simpletibr/simplicio 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-24 30 → 2026-12-23 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f95fc20cc9b7` · [字段定义](../../DATASET.md)*
