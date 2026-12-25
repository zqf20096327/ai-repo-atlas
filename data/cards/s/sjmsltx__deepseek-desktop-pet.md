# sjmsltx/deepseek-desktop-pet

⭐ 19 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/sjmsltx/deepseek-desktop-pet) · 个人维护 · 中文 README

**给 Windows 用户的桌面 AI 陪伴助手：双角色、长期记忆、工具调用**

基于 PySide6 与 DeepSeek API 的 Windows 桌面 AI 陪伴助手，提供双角色（Flash/Pro）人设、三层长期记忆（BM25 + 可选向量检索）、工具调用（时间/天气/提醒/待办/PowerShell/网页搜索/MCP/插件）、主动关心机制、15 个小游戏、Live2D 显示模式、语音朗读与离线语音输入、办公文档生成。Windows 提供约 238 MB 便携包解压即用；Live2D 模式仅源码运行并需自行安装依赖，便携版不含。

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

- 三层记忆系统：BM25 + 可选向量检索（自适应阈值）+ 自动事实抽取，LLM 重排默认关闭
- 工具调用：时间/天气/提醒/待办/PowerShell/网页搜索/MCP 服务器/可安装插件
- 主动关心：链式唤醒 + 定时回访，叠加久坐/空闲感知与早安日报
- 好感度 0–200 + XP 等级双轴养成与五阶段人设进化

## 适用场景

- 在 Windows 桌面上通过对话与动画角色陪伴聊天
- 让 AI 助手管理提醒、待办并生成表格/文档/PPT
- 用记忆星图回顾与整理共同经历

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: 一只住在你电脑里的 Q 版桌宠：会陪你聊天、帮你干活、还能主动关心你。
> L18: > 基于 PySide6 + DeepSeek API 的桌面 AI 陪伴助手，支持双角色、长期记忆、工具调用、主动关心机制。
> L72: **DeepSeek Desktop Pet** is a local-first AI desktop companion for Windows, built with **PySide6 (Qt) + the DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "sjmsltx/deepseek-desktop-pet 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `29edac005af5` · [字段定义](../../DATASET.md)*
