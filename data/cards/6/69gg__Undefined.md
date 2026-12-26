# 69gg/Undefined

⭐ 267 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/69gg/Undefined) · 个人维护 · 中文 README

**QQ/微信 AI 机器人平台：认知记忆+多 Agent 技能**

基于异步 Python 的 QQ/微信机器人平台，通过 OneBot V11 接入 QQ，经 WeChat ClawBot/iLink 支持微信私聊。核心为三层记忆架构（短期笔记、向量化认知记忆、置顶便签）与 Tools/Agents 分离的 Skills 系统，内置代码分析、网页搜索、B 站视频解析、arXiv 论文、表情包库、本地知识库（ChromaDB）等能力，提供 WebUI、Tauri 管理控制台与聊天客户端，支持多模型池轮换与消息/定时触发的自动化工作流。以 PyPI 包与源码方式分发。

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

- 三层记忆架构：向量化认知记忆、时间衰减排序、MMR 去重、用户/群画像
- Skills 系统区分原子工具与智能 Agent，支持热重载与按需工具加载
- 本地知识库向量化文本到 ChromaDB，支持关键词/语义检索
- WebUI 可视化工作流编辑器与多平台客户端（Windows/macOS/Linux/Android）

## 适用场景

- 给 QQ 群部署带长期记忆的多 Agent 聊天机器人
- 让机器人自动解析群内分享的 B 站视频/arXiv 论文/GitHub 仓库
- 搭建可远程管理的微信私聊 AI 助手
- 用可视化工作流配置关键词/定时触发的自动化任务

## 场景标签

`聊天机器人` `AI 助手` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18:  Undefined is a high-performance bot platform built on an asynchronous Python architecture. It connects to QQ via O
> L35:  - **Cognitive Memory** (`end.observations` + `cognitive.*`): The core layer. The AI actively extracts factual new 

## 星数曲线

```mermaid
xychart-beta
    title "69gg/Undefined 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 264 --> 270
    line [265, 266, 267, 266, 268, 269, 267, 266, 265, 266, 267, 267]
```

2026-11-27 265 → 2026-12-26 267（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `77bbcce9734a` · [字段定义](../../DATASET.md)*
