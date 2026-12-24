# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**Windows 本地 AI 工作台：让模型动手办事、可撤销、可离线**

面向 Windows 的本地 AI 工作台，通过 OpenAI 兼容/Anthropic Messages 端点或本机 Claude Code、Kimi Code 命令行驱动模型，在用户电脑上执行读写文件、跑脚本、操作 Office 与桌面、派发子代理等任务。核心机制包括五档权限与工具三级审批、文件检查点与对话回溯、NDJSON 审计日志、8 套多 Agent 编排模板、管家线程管理、可选 ACC 桌面控制组件（108 个工具）以及默认只监听 127.0.0.1 的本机加固。后端为单文件零 npm 依赖，发布包自带 Node 运行时，解压后双击脚本即可运行，支持纯离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个原生工具 + 可选 ACC 组件 108 个桌面/Office 工具
- 文件检查点、整轮回滚与对话回溯的撤销机制
- 8 套多 Agent 编排模板、10 种节点角色与图形编辑器
- 支持 OpenAI 兼容/Anthropic 端点、本机 Ollama/LM Studio 与 Claude Code/Kimi Code，线程中途可换引擎

## 适用场景

- 不写代码地整理文件夹、合并 Excel、汇总 PDF、写周报
- 在纯内网/离线环境下让 AI 处理本地文件与办公任务
- 发起深度调研、代码审计等技术选型的多 Agent 协作
- 让 AI 操作桌面与 Office 并能逐条撤销文件改动

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **把「和模型聊天」变成「让模型替你把事办完」——在你自己的 Windows 电脑上，接上本机或内网模型，离线也能用。**
> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L69: 市面上的 AI 工具大多是这三类之一：云端聊天应用（只能说）、编程 CLI Agent（给程序员用）、云端自动化 Agent（活在别人的服务器上）。如意占的是它们都没占的位置：**在本机、真动手、可撤销、不写代码的人也能放心用**

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-12", "2026-12-24"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-11-25 51 → 2026-12-24 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `bb3a8b304489` · [字段定义](../../DATASET.md)*
