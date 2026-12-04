# thousandflowers/skillreaper

⭐ 69 · Go · MIT · 推送 2026-11-18 · [GitHub](https://github.com/thousandflowers/skillreaper) · 个人维护

**从会话记录测量并清理 agent 未使用的技能/MCP/子代理**

针对 AI agent 上下文膨胀的测量与清理 CLI：读取本机会话 transcript 与配置文件，统计每个已加载的 skill、MCP server、subagent 的实际触发次数，按 REAP/MUTE/KEEP/REVIEW 等判定分组并给出理由，支持可逆隔离（prune/restore）、描述剥离（mute）、懒加载路由建议与快照对比。默认全本地执行、零遥测，仅实验性 reinvest 命令经 claude -p 调用模型。发布渠道包括 npm、Homebrew 与各平台静态二进制，也可作为 Claude Code 插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于真实 transcript 证据测量技能/MCP/agent 使用率与 token 消耗
- reap prune 可逆隔离，带版本化 manifest 与原子写入
- reap why 展示单项判定的完整证据链
- 测量侧只读，写操作集中在 Act 层且可撤销

## 适用场景

- 清理积累数月的 agent 技能与 MCP server，降低每会话 token 开销
- 排查哪些已加载配置从未实际触发
- 在 Claude Code / Codex 等工具的多项目环境中定位无效配置

## 场景标签

 · 领域:开发者工具/agent 上下文管理

## 证据(README 行号)

> L14:  skillreaper finds the unused skills, MCP servers and subagents
> L39: **One command. Zero config.** It reads your real session transcripts, finds
> L49: skillreaper is a **measuring instrument** for your agent's context window.

## 星数曲线

```mermaid
xychart-beta
    title "thousandflowers/skillreaper 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-04"]
    y-axis "stars" 61 --> 70
    line [62, 64, 65, 66, 67, 68, 69, 69]
```

2026-11-01 62 → 2026-12-04 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8d3257fc8bca` · [字段定义](../../DATASET.md)*
