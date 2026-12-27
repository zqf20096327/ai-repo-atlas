# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**Windows 本地 AI 工作台：让模型动手办事、可撤销、可离线**

clean-room 实现的 Windows 本地 AI 工作台，面向不写代码的知识工作者与进阶用户。接入 Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Ollama/LM Studio），或本机的 Claude Code / Kimi Code 命令行作为引擎，模型可读写文件、跑脚本、操作 Office 与桌面、派子代理协作。核心机制包括五档权限、文件检查点与逐条/整轮回滚、NDJSON 审计日志、管家视角的线程看管，以及 8 套多 Agent 模板。发布包为 zip，自带 Node 运行时，零 npm 依赖，离线可用。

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

- 127 个原生工具 + 可选 ACC 桌面控制组件 108 个工具
- 五档权限与文件检查点，改动可单条撤销或整轮回滚
- 8 套多 Agent 模板、10 种角色，按节点难度指派模型
- 引擎可切换：OpenAI 兼容端点、Anthropic Messages、Claude Code / Kimi Code

## 适用场景

- 整理文件夹、合并 Excel、汇总 PDF、写周报等日常办公
- 内网/合规环境下纯离线运行，模型端点只指向内网
- 跑脚本、审代码、多 Agent 调研与选型
- 定时任务自动化，如每周整理新增文件生成周报素材

## 场景标签

`多智能体` `GUI 自动化` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L151: |**引擎：任意模型端点**|OpenAI 兼容端点（Chat Completions 或 Responses API）与 Anthropic Messages 端点（官方或兼容网关），不内置厂商预设；本机 Ollama / L
> L74: |**127 个原生工具 · 108 个 ACC 工具**|包含文件、终端、搜索、Git、联网、Office 交接、跨线程回读、子代理编排及管家工具；可选的桌面控制组件 ACC 再提供截图 / OCR / UIA / 键鼠 / 窗

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-12", "2026-12-27"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-11-28 52 → 2026-12-27 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `024aac65d2c5` · [字段定义](../../DATASET.md)*
