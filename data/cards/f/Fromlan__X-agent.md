# Fromlan/X-agent

⭐ 28 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Fromlan/X-agent) · 个人维护 · 中文 README

**面向 Godot 4 开发者的桌面 AI 编程助手客户端**

基于 Pi SDK 构建的 Windows 桌面应用，让开发者在同一会话中修改 Godot 4 项目的脚本与场景、调用编辑器并读取运行报错。提供 27 个 Godot 工具、四种工作模式（智能体/调研/计划/目标）、基于 Git 检查点的改动撤回，以及独立的游戏策划会话（写入限定在 game-design/ 目录）。模型与认证由用户自行配置，内置 godot-docs 文档知识库技能包。目前仅提供 Windows 安装包，项目处于 Beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 27 个 Godot 编辑器工具：场景节点查询、运行报错收集、资源导入导出等
- 四种工作模式：Agent/Ask/Plan/Goal，含只读限制与轮次 Token 预算控制
- Shadow Git 检查点保存改动历史，支持 Diff 查看与撤回
- DeepSeek 官方接口专属扩展：网页搜索、文档上传、语音转文字与朗读

## 适用场景

- 在对话中让 Agent 修改 Godot 项目脚本和场景并获取运行报错
- 先做只读调研和计划，确认后再执行代码改动
- 为 Godot 游戏项目编写并整理玩法、系统、数值设计文档
- 管理多个 Godot 引擎版本并为项目指定专用版本

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向 Godot 4 的桌面 AI 开发助手
> L16: X-agent 让你在同一个会话里修改 Godot 项目的脚本和场景、调用编辑器、查看运行报错。动手前可以先调研和制定计划，也可以单独开一个策划会话，整理玩法、系统和数值文档。
> L18: 客户端基于 Pi SDK 构建，使用你配置的模型和认证。项目仍处于 Beta 阶段，目前提供 Windows 安装包，界面语言为中文。

## 星数曲线

```mermaid
xychart-beta
    title "Fromlan/X-agent 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ccb322766b4f` · [字段定义](../../DATASET.md)*
