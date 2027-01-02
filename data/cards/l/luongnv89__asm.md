# luongnv89/asm

⭐ 983 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/luongnv89/asm) · [官网](https://luongnv.com/asm) · 个人维护

**为 AI 编码 agent 安装与管理技能的 CLI**

asm（agent-skill-manager）是一个面向 AI agent 与自动化场景的可脚本化 CLI，统一管理分散在 Claude Code、Codex、Cursor 等 21 个工具中的技能目录：提供跨工具清单（asm list）、搜索、安装校验、安全扫描、重复与语义重叠审计、token 上下文占用统计与驻留降级建议。所有命令支持 --json 与 --yes 非交互使用，另提供可选 TUI。需 Node.js 22+ 与 git，通过 npm 或 curl 脚本安装，MIT 许可、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理 21 个 provider 的技能，含清单、搜索、审计
- 安装前安全扫描：shell 执行、网络访问、凭据暴露检查
- token 上下文占用统计与驻留审计（residency demotion ladder）
- asm get 免安装读取技能正文，支持 stdout 管道与来源分层报告

## 适用场景

- 为多个 AI 编码工具集中盘点与去重已安装技能
- 控制技能占用的系统提示 token 预算
- 在 CI 或 agent 脚本中非交互式安装/审计技能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **agent-skill-manager** (`asm`) is a scriptable CLI built for AI agents and automation — install, search, audit, an
> L33: |**Providers**|21 providers (Agents, Claude Code, Pi, OpenCode, Codex, …)|

## 星数曲线

```mermaid
xychart-beta
    title "luongnv89/asm 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 975 --> 985
    line [976, 977, 978, 979, 980, 981, 984, 983, 983]
```

2026-12-04 976 → 2027-01-02 983（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `129cc17c14a6` · [字段定义](../../DATASET.md)*
