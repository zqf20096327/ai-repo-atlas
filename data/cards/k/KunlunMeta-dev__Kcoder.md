# KunlunMeta-dev/Kcoder

⭐ 31 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/KunlunMeta-dev/Kcoder) · [官网](https://github.com/KunlunMeta-dev/Kcoder/releases) · 组织维护 · 中文 README

**面向开发者与团队的 agentic 编码工作台：CLI/TUI 加桌面端**

KCoder 是昆仑元开发的 agentic AI 编码平台，提供 Studio 桌面端与 Rust 实现的 CLI/TUI 两类入口。核心机制包括：专家（可保存的任务配置）、子代理拆解长程任务、工作流编排与定时执行、连接器接入飞书/QQ/微信/钉钉等聊天、本地推理引擎管理（llama.cpp + GGUF）、Rust SDK 工具插件、服务器知识库检索、个人 Wiki 与确认制记忆。Windows 提供安装包，Linux 从源码编译，CLI 不含 KWorker 界面。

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

- Studio 桌面端与 CLI/TUI 双入口，支持本机/远程运行目标分离管理
- 本地推理引擎管理：检测硬件、安装 llama.cpp、下载/导入 GGUF 并调整 GPU 卸载层数
- 子代理拆解长程任务、多模型群聊讨论、跨会话通讯与工作流定时执行
- Rust SDK 插件体系：stdio MCP 通讯、社区插件目录与多平台打包

## 适用场景

- 让助手读取项目文件、运行命令、定位问题并检查代码改动
- 通过飞书/钉钉等聊天通道把消息绑定到已有任务继续推进
- 在本地机器下载 GGUF 模型离线推理，无外部 API 也能工作
- 把 Claude Code 或 Codex 的历史会话迁入继续工作

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: KCoder 提供 Studio 图形界面和 CLI/TUI 终端入口。你可以描述目标、附上资料，让助手读取文件、运行工具、搜索网页并推进任务；也可以选择专家、复用工作流，或在原会话中继续已有工作。本机和远程运行目标分别管理模型、
> L91: 在 Studio 完整桌面端选择 **当前计算机**，打开 **设置 → 模型与 API → 本地模型**。在这里可以安装 llama.cpp 推理引擎、管理 GGUF 权重，并在会话的模型选择器中使用已登记的本地模型。
> L206: ## 开发 Rust 工具插件

## 星数曲线

```mermaid
xychart-beta
    title "KunlunMeta-dev/Kcoder 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 34
    line [11, 12, 17, 29, 31, 32, 31, 31]
```

2026-11-13 11 → 2026-12-12 31（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bdb24e163f95` · [字段定义](../../DATASET.md)*
