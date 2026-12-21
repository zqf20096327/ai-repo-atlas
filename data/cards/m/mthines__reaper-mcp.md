# mthines/reaper-mcp

⭐ 53 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mthines/reaper-mcp) · [官网](https://reaper-mcp.vercel.app) · 个人维护

**让 AI 在 REAPER 中测量并执行混音/母带的 MCP 服务器**

一个面向 REAPER DAW 的 MCP 服务器：用户在 Claude Code 中用自然语言描述听感，AI 通过桥接脚本读取会话中每条轨道的 LUFS、true peak、频谱、立体声相关度与 crest factor，再用用户已安装的插件执行增益、压缩等调整，并在改动前后保存快照、记录单步撤销。内存层 LoreKit 存储插件知识与用户纠正形成的教训，可选接入，未接入也能工作。要求 REAPER 6+ 与 Node.js 20+，通过 git clone 脚本或 ReaPack 安装，支持 macOS/Windows/Linux。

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

- 改动前测量、改动后复测，提供数值而非预设
- 使用用户已安装的插件（如 FabFilter Pro-Q 3 或回退 ReaEQ）
- 每次改动前后自动保存快照，单步 REAPER 撤销
- LoreKit 记忆插件知识与用户纠正，可本地运行或远程接入

## 适用场景

- 用一句话完成增益分级、人声链搭建或低频清理
- 针对 Spotify 等平台响度目标生成母带处理链
- 让 AI 只出分析报告不改工程的混音诊断
- 跨项目保留对插件与个人口味的知识积累

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: reaper-mcp — Mix by asking. Type what you hear and an AI mix engineer inside your REAPER session does it.
> L8: **Type what you hear. It measures, decides and makes the change live in your REAPER session.**
> L77: You describe what you hear, Claude measures and decides, REAPER changes live. Every change: snapshot, measure, deci

## 星数曲线

```mermaid
xychart-beta
    title "mthines/reaper-mcp 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 38 --> 54
    line [39, 40, 41, 42, 45, 46, 48, 49, 50, 51, 52, 53, 53]
```

2026-11-22 39 → 2026-12-21 53（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ba03847314f8` · [字段定义](../../DATASET.md)*
