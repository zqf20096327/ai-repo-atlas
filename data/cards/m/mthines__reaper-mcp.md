# mthines/reaper-mcp

⭐ 53 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mthines/reaper-mcp) · [官网](https://reaper-mcp.vercel.app) · 个人维护

**让 AI 在 REAPER 里混音、路由和母带的 MCP 服务器**

一个面向 REAPER DAW 的 MCP 服务器：用户在 Claude Code 中用自然语言描述听感，代理先测量轨道（LUFS、真峰值、频谱、立体声相关度、crest factor），使用用户已安装的插件做出调整，再复测验证。每次改动前后保存快照并记录为单个 REAPER undo 步骤。内置九个技能命令（/mixer、/critique、/editing、/mastering、/teach、/learn-plugin 等）；通过 LoreKit 记忆库持久化插件记录与用户偏好，无 LoreKit 时仍可运行。需要 REAPER 6+、Claude Code 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改动前测量真实轨道、改动后复测验证的工作流
- 使用用户已安装的插件，并支持 /learn-plugin 学习新插件
- LoreKit 记忆：插件记录、纠错教训与跨项目跟随，可本地文件模式替代
- 提供 /teach 面向 REAPER 新手的教学模式

## 适用场景

- 用自然语言让 AI 完成增益分级、人声链、母带处理等混音操作
- 让 AI 只分析并给出混音报告而不改动工程（/critique）
- 让 AI 学习自己拥有的插件并沉淀使用经验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: reaper-mcp — Mix by asking. Type what you hear and an AI mix engineer inside your REAPER session does it.
> L77: You describe what you hear, Claude measures and decides, REAPER changes live. Every change: snapshot, measure, deci
> L119: ## 🚀 Install in 3 steps

## 星数曲线

```mermaid
xychart-beta
    title "mthines/reaper-mcp 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 38 --> 54
    line [39, 40, 41, 42, 45, 46, 48, 49, 50, 51, 52, 53]
```

2026-11-21 39 → 2026-12-19 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5745da3b374` · [字段定义](../../DATASET.md)*
