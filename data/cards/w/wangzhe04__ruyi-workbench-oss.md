# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**Windows 本地 AI 工作台：让模型动手办事，可撤销、可离线**

clean-room 实现的 Windows 本地 AI 工作台，后端为单文件 Node 应用（零 npm 依赖），双击脚本启动，无需命令行。接任意模型端点（Anthropic Messages、OpenAI 兼容、本机 Ollama/LM Studio）或 Claude Code/Kimi Code CLI 后，可读写文件、跑脚本、操作 Office/桌面、多 Agent 编排。核心机制：五档权限、文件检查点单条撤销与整轮回滚、NDJSON 审计日志、管家视角管理多线程任务。含 128 个原生工具、8 套多 Agent 模板、692 项 e2e 测试。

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

- 128 个原生工具与可选 ACC 桌面控制组件（108 个工具，OCR+UIA）
- 文件检查点可逐条撤销、对话与文件一起回退
- 8 套多 Agent 编排模板、10 种节点角色与协作画布
- 纯离线可用，服务仅监听 127.0.0.1，零遥测

## 适用场景

- 不写代码地整理文件夹、合并 Excel、汇总 PDF、写周报
- 一句话发起多 Agent 深度调研并核验来源
- 内网/离线环境下让 AI 在本机安全办事
- 审代码、定位 bug、跑脚本等进阶工程任务

## 场景标签

`AI 助手` `多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L69: 市面上的 AI 工具大多是这三类之一：云端聊天应用（只能说）、编程 CLI Agent（给程序员用）、云端自动化 Agent（活在别人的服务器上）。如意占的是它们都没占的位置：**在本机、真动手、可撤销、不写代码的人也能放心用**
> L121: 「让 AI 动手」的前提是「动错了能收回来」：

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-12", "2026-12-23"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-24 50 → 2026-12-23 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `78292295ee92` · [字段定义](../../DATASET.md)*
