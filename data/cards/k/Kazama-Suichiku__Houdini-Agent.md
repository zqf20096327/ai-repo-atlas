# Kazama-Suichiku/Houdini-Agent

⭐ 392 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Kazama-Suichiku/Houdini-Agent) · [官网](https://houdini-agent.com/) · 个人维护 · 中文 README

**在 Houdini/UE/Unity/Blender 中按描述搭建场景的 AI agent**

运行于 Windows 桌面端与 CLI（hagent）的 AI agent，接入 SideFX Houdini、Unreal Engine、Unity 与 Blender 的运行中编辑器：根据自然语言描述创建节点网络、编写 VEX/Python、保存 HDA、渲染 ROP，并截取视口读取错误与 cook 时间后自行修正。内置 80+ 技能（其中 38 个面向 Houdini 21），通过 API key 或 ChatGPT/Claude/Google 订阅登录接入模型；场景变更以 Keep/Undo 分组并支持检查点回滚，默认拒绝危险 Python 与 shell 命令。可通过 hagent mcp 把同一套技能暴露给 Claude Code、Codex 等其他 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类 DCC/引擎内创建节点、写 VEX 与 Python、保存 HDAs，支持 Keep/Undo 与检查点回滚
- 捕获视口、读取错误与 cook 时间并自动修正
- 80+ 内置技能（38 个面向 Houdini 21），插件目录含 1000+ skill pack 与连接器
- hagent mcp 可向 Claude Code/Codex 等外部 agent 提供 150+ 工具

## 适用场景

- 用一句话在 Houdini 里生成带地形、道路、村庄、水域的场景
- 在 UE/Unity 中让 agent 编辑关卡、材质、Blueprint 或 C# 脚本
- 把模型在 Houdini、Blender、UE、Unity 之间转换传输
- 在 Claude Code/Codex 中调用 hagent 的 Houdini 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI agent that works inside SideFX Houdini, Unreal Engine, Unity and Blender. Describe the scene you want. It bui
> L35:  Bring your own model Claude, GPT, Gemini, DeepSeek and more, by API key or by signing in to a subscription.
> L100: - Houdini, Unreal Engine, Unity and Blender: 150+ tools for scenes, nodes, code, materials, rendering and viewport

## 星数曲线

```mermaid
xychart-beta
    title "Kazama-Suichiku/Houdini-Agent 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 375 --> 393
    line [376, 377, 378, 379, 381, 382, 383, 386, 387, 389, 390, 391, 392, 392]
```

2026-12-09 376 → 2027-01-02 392（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ed3df36734f9` · [字段定义](../../DATASET.md)*
