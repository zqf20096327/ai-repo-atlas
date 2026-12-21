# KunlunMeta-dev/Kcoder

⭐ 32 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/KunlunMeta-dev/Kcoder) · [官网](https://github.com/KunlunMeta-dev/Kcoder/releases) · 组织维护 · 中文 README

**给开发者的 agentic 编码工作台：代码任务、工具执行与多目标运行**

由昆仑元开发的 agentic AI 编码平台，提供 Studio 桌面端与 CLI/TUI 两种入口。用户描述目标并附资料后，助手可读取文件、运行工具、搜索网页、拆解子代理推进长程任务。机制上支持专家配置、工作流编排、MCP/插件/Skills 扩展、权限与沙箱、跨会话通讯及服务器知识库检索；本地可安装 llama.cpp 引擎运行 GGUF 模型。Windows 提供安装包，Linux 从源码构建 CLI/TUI；CLI 不含 KWorker 办公界面。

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

- Studio 桌面端 + CLI/TUI 双入口，支持本机与远程运行目标
- 子代理拆解长程任务，群聊让多模型多角色讨论方案
- 本地推理引擎管理：检测硬件、安装 llama.cpp、下载 GGUF
- Rust SDK 工具插件体系，支持 MCP、Skills 与社区插件市场

## 适用场景

- 让助手读取项目文件、运行命令、定位并解释测试失败
- 把重复步骤编排为工作流并定时执行
- 在本机下载 GGUF 模型进行本地推理
- 通过 Rust SDK 开发并发布自己的工具插件

## 场景标签

`编码 Agent` `工作流自动化` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L14: KCoder 提供 Studio 图形界面和 CLI/TUI 终端入口。你可以描述目标、附上资料，让助手读取文件、运行工具、搜索网页并推进任务；也可以选择专家、复用工作流，或在原会话中继续已有工作。本机和远程运行目标分别管理模型、
> L29: - **推进长程任务**：将任务拆解给子代理，查看各自进度，在原会话中继续跟进和汇总结果。
> L91: ## 本地推理引擎管理（Beta）

## 星数曲线

```mermaid
xychart-beta
    title "KunlunMeta-dev/Kcoder 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-09", "2026-12-20", "2026-12-21"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 31, 32, 32]
```

2026-11-22 29 → 2026-12-21 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4f88e7cea58b` · [字段定义](../../DATASET.md)*
