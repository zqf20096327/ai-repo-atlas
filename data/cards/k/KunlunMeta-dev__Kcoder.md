# KunlunMeta-dev/Kcoder

⭐ 32 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/KunlunMeta-dev/Kcoder) · [官网](https://github.com/KunlunMeta-dev/Kcoder/releases) · 组织维护 · 中文 README

**面向开发者的 agentic 编程/办公平台，多会话协作完成任务**

由昆仑元开发的桌面端（Studio）与终端 TUI（kcoder）双形态智能体平台，分编程（KCoder）与办公（KWorker）两种模式。提供子代理分工、团队项目依赖图编排、群聊与跨会话通讯、工作流与定时任务、连接器（飞书/QQ/微信等）、服务器知识库检索、个人 Wiki 与长期记忆、自进化学习机制。内置 llama.cpp 本地推理引擎管理，可下载 GGUF 权重；支持迁入 Claude Code/Codex 会话，并提供 Rust 工具插件 SDK 与社区插件目录。Windows/macOS/Linux 提供安装包，源码安装需 Rust 1.95。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理角色（explore/plan/review/verifier）与会话内分工协作
- 本地推理引擎管理：检测硬件、安装 llama.cpp、下载 GGUF 权重
- 团队项目按任务依赖图编排，支持工作区执行与仅报告两种启动方式
- Rust 插件 SDK 与 stdio MCP、社区插件市场目录

## 适用场景

- 让多个会话按依赖分工完成编程或文档任务
- 在本机用 GGUF 权重离线运行模型进行代码修改
- 接入飞书/企业微信等聊天入口远程驱动任务
- 用工作流定时执行重复性步骤

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **用 KCoder 写代码、处理资料，让多个会话按分工协作。**
> L26: |修改代码、运行测试，或整理文档和表格|在 KCoder 与 KWorker 中选择模式，提交要求并预览交付文件|
> L53: 可以直接要求助手“先找出影响登录的代码，再让另一名代理审查修改，最后汇总测试结果”。主会话通过 `Agent` 分派工作，常用角色包括通用执行 `general-purpose`、只读探索 `explore`、规划 `plan`、

## 星数曲线

```mermaid
xychart-beta
    title "KunlunMeta-dev/Kcoder 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-20", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8cc0f403ab03` · [字段定义](../../DATASET.md)*
