# miaotouy/aio-hub

⭐ 146 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/miaotouy/aio-hub) · [官网](http://aiohub-app.com) · 个人维护 · 中文 README

**本地优先的 AI 桌面工作台：LLM 对话、Agent 运行时与多工具集成**

基于 Vue 3 + Bun、Electron/Tauri 双桌面宿主的本地优先 AI 工作站。旗舰功能为模块化 LLM 对话工作区：统一上下文管道（正则清洗、RAG 检索、世界书注入、Token 限制）、上下文压缩、74 个动态宏、兼容 SillyTavern 正则与世界书，以及非线性对话树管理。同时提供面向人类的桌面工具链（网页蒸馏、OCR、窗口自动化、Git、FFmpeg、媒体生成），并通过工具注册表与 VCP 协议让 Agent 在审批策略下调用受控方法。提供 Windows/macOS/Linux 安装包，源码构建需 Bun、Node.js、Rust 等环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一上下文管道：可视化排序、插件化扩展的多阶段处理器架构
- 兼容 SillyTavern 角色（V2/V3 PNG/JSON）、正则、快捷动作与世界书
- Agent 运行时：工具注册表 + 审批策略 + VCP 双向互操作
- 三种插件类型（JavaScript/Native/Sidecar）扩展 UI、服务与 Agent 方法

## 适用场景

- 高度自定义的本地 LLM 对话与角色扮演工作区
- 将本地工具以受控方式共享给 Agent 自动调用
- 导入并继续编辑 SillyTavern 角色卡与世界书
- 桌面一站式文本、OCR、媒体与 Git 工具使用

## 场景标签

`聊天机器人` `RAG` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L6:  本地优先的 AI 能力枢纽 | 人类工作台与 Agent 运行时
> L48: AIO Hub 的聊天功能是一个专为复杂任务和深度探索而设计的、高度模块化的**对话式 AI 智能体工作站**。

## 星数曲线

```mermaid
xychart-beta
    title "miaotouy/aio-hub 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 143 --> 148
    line [144, 145, 146, 147, 146, 146]
```

2026-11-24 144 → 2026-12-23 146（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9cc1b1d8bf91` · [字段定义](../../DATASET.md)*
