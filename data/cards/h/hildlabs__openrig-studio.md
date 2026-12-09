# hildlabs/openrig-studio

⭐ 32 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/hildlabs/openrig-studio) · [官网](https://hildlabs.github.io/openrig-studio/) · 个人维护

**用已订阅的 AI 为 Roblox R15/R6 生成动画的工具**

本地 Node.js 应用：用户描述动作后，将含骨骼约束与缓动规则的系统提示发送给已接入的模型（Claude Code、Codex CLI 或 API key），模型输出关键帧 JSON，管线再做归一化、IK 求解、脚步锁定与问题检查，结果在 3D rig 预览、多模型同步对比，并通过 Roblox Studio 自带的 MCP server 发送到 Studio 或导出 .rbxmx。生成需本地安装；仅支持 R15/R6 人形 rig；应用免费但消耗订阅用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型输出关键帧 JSON，管线执行 IK、脚步锁定与关节异常检查
- 多模型一次提示同步对比播放
- 通过 Studio 内置 MCP server 发送/播放/导入动画
- 本地运行，密钥仅存本机，服务器仅监听 127.0.0.1

## 适用场景

- 给 Roblox 角色快速生成 idle/走/挥手等动画草稿再手动打磨
- 用同一提示对比不同模型生成的动画质量
- 在 Studio 中把 AI 生成的动画导入 Animation Editor 继续编辑

## 场景标签

 · 领域:游戏开发/动画工具

## 证据(README 行号)

> L3: Generate Roblox R15 and R6 animations with the AI you already pay for. Describe a motion, watch it on a 3D rig, twea
> L22: You need Node.js 22 or newer and at least one AI provider:
> L75: 1. Your request goes to the chosen model together with a system prompt that teaches the rig (`prompts/system.md` fo

## 星数曲线

```mermaid
xychart-beta
    title "hildlabs/openrig-studio 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-09"]
    y-axis "stars" 17 --> 33
    line [18, 19, 20, 22, 24, 25, 26, 27, 28, 30, 32, 32]
```

2026-11-10 18 → 2026-12-09 32（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c387de03292a` · [字段定义](../../DATASET.md)*
