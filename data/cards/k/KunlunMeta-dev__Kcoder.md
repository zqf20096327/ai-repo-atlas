# KunlunMeta-dev/Kcoder

⭐ 32 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KunlunMeta-dev/Kcoder) · [官网](https://github.com/KunlunMeta-dev/Kcoder/releases) · 组织维护 · 中文 README

**给开发者和办公用户的 agentic 编程/任务平台**

KCoder 由昆仑元开发，提供 Studio 桌面端与 CLI/TUI 两个入口：用户描述目标后，助手可读取文件、运行工具、搜索网页并推进任务；编程模式（KCoder）与办公模式（KWorker）分别处理代码工程与文档表格任务。机制上支持专家模板、子代理拆解长程任务、群聊多模型讨论、个人 Wiki 与记忆、自进化技能改进，并通过 Skills、MCP 与 Rust 工具插件扩展能力。源码快照与 Windows 安装包发布于 Releases。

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

- Studio 桌面端 + CLI/TUI 双入口，本机与远程运行目标分别管理
- 本地推理引擎管理：安装 llama.cpp、下载 GGUF、检测硬件选择 CUDA/Vulkan/CPU 后端
- 子代理拆解长程任务、群聊多模型讨论、跨会话通讯与定时工作流
- Rust SDK 工具插件体系，通过 Skills/MCP/插件扩展

## 适用场景

- 在会话中完成代码修改、审查、测试与问题排查
- 整理文档、分析表格、研究资料并生成交付物
- 从模型市场下载 GGUF 在本机运行模型
- 把飞书、QQ、微信、钉钉等聊天接入已有任务

## 场景标签

`工作流自动化` `编码 Agent` `推理引擎` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **在一个工作台里处理代码、资料和多步任务。**
> L14: KCoder 提供 Studio 图形界面和 CLI/TUI 终端入口。你可以描述目标、附上资料，让助手读取文件、运行工具、搜索网页并推进任务；也可以选择专家、复用工作流，或在原会话中继续已有工作。本机和远程运行目标分别管理模型、
> L32: - **在本机运行模型**，检测硬件并安装推理引擎，从模型市场下载 GGUF 或导入已有权重。

## 星数曲线

```mermaid
xychart-beta
    title "KunlunMeta-dev/Kcoder 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-09", "2026-12-20", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-24 31 → 2026-12-23 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f27ec0f8d0a7` · [字段定义](../../DATASET.md)*
