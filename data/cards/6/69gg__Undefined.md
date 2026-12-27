# 69gg/Undefined

⭐ 267 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/69gg/Undefined) · 个人维护 · 中文 README

**基于认知记忆架构的 QQ/微信多 Agent 机器人平台**

基于异步 Python 架构的 QQ/微信机器人平台，经 OneBot V11 连接 QQ，并支持微信 ClawBot/iLink 私聊。内置三层分级记忆架构（短期记忆、向量化认知记忆、置顶便签），提供 Tools/Agents 分离的 Skills 系统、多模型池、本地知识库、Meme 图库、自动化工作流与 MCP 接入。附带浏览器 WebUI 与 Tauri 跨平台管理/聊天客户端，可通过 pip 作为 Python 库嵌入使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层分级记忆架构：向量化认知记忆支持语义检索、时间衰减排序与用户画像
- Skills 系统分离原子工具与智能 Agent，支持热重载与按需工具加载
- 多模型池轮询/随机/并发对比选优，支持 MCP 与 Anthropic Skills（SKILL.md）
- WebUI 可视化工作流编辑器与跨平台 Console/Chat 客户端

## 适用场景

- 为 QQ 群/私聊部署带长期记忆的 AI 机器人
- 通过微信 iLink 私聊接入同一套记忆与权限体系
- 用可视化工作流编排关键词触发的自动化任务
- 作为 Python 库嵌入自己的应用调用其记忆与 Skills 组件

## 场景标签

`聊天机器人` `Agent 记忆` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14:  Undefined is a high-performance bot platform built on an asynchronous Python architecture. It connects to QQ via O
> L31:  - **Cognitive Memory** (`end.observations` + `cognitive.*`): The core layer. The AI actively extracts factual new 

## 星数曲线

```mermaid
xychart-beta
    title "69gg/Undefined 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 264 --> 270
    line [265, 266, 267, 266, 268, 269, 267, 266, 265, 266, 267, 267]
```

2026-11-28 265 → 2026-12-27 267（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f242faa6db30` · [字段定义](../../DATASET.md)*
