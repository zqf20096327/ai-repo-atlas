# mthines/reaper-mcp

⭐ 52 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/mthines/reaper-mcp) · [官网](https://reaper-mcp.vercel.app) · 个人维护

**REAPER 用户的 MCP 服务器：用自然语言让 AI 完成混音母带**

面向 REAPER DAW 用户的 MCP 服务器：在 Claude Code 中用英文描述听感，由 AI 测量轨道（LUFS、频谱、立体声宽度、动态）后使用用户已安装的插件直接在会话中做出调整，并在前后保存快照与生成 REAPER 撤销步骤。记忆层 LoreKit 记录插件使用经验与用户纠正（可选，不接也能用）。依赖 REAPER 6+、Claude Code、Node.js 20+，提供安装脚本与 ReaPack 安装途径，含 /mixer、/mastering、/critique 等 9 个技能命令。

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

- 修改前测量轨道指标、修改后复测验证（LUFS/频谱/立体声/动态）
- 使用用户已安装的插件执行调整，支持 FabFilter Pro-Q 3 / ReaEQ 等
- LoreKit 记忆层保存插件记录与纠正教训，跨项目跟随
- 每次修改保存前后快照，单步 REAPER 撤销

## 适用场景

- 用对话完成增益分级、人声链、鼓组总线等混音操作
- 对母带按目标平台响度做处理（如 Spotify）
- 让 AI 只出分析报告不改工程（/critique）
- 教学场景下逐步学习 REAPER 概念（/teach）

## 场景标签

 · 领域:音乐制作/音频工具

## 证据(README 行号)

> L8: **Type what you hear. It measures, decides and makes the change live in your REAPER session.**
> L77: You describe what you hear, Claude measures and decides, REAPER changes live. Every change: snapshot, measure, deci
> L121: 1. Get REAPER, Claude Code and Node.js. 2. Paste one command. 3. Click Run on mcp_bridge.lua in REAPER.

## 星数曲线

```mermaid
xychart-beta
    title "mthines/reaper-mcp 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 38 --> 53
    line [39, 40, 41, 42, 45, 46, 48, 49, 50, 51, 52, 52]
```

2026-11-21 39 → 2026-12-17 52（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ceac349bca29` · [字段定义](../../DATASET.md)*
