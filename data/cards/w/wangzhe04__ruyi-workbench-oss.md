# wangzhe04/ruyi-workbench-oss

⭐ 54 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/wangzhe04/ruyi-workbench-oss) · [官网](https://github.com/wangzhe04/ruyi-workbench-oss/releases) · 个人维护 · 中文 README

**给不写代码者用的 Windows 本地 AI 工作台，动手办事可撤销**

clean-room 实现的 Windows 本地 AI 工作台，通过 OpenAI 兼容端点、Anthropic Messages 端点或本机 Claude Code / Kimi Code 命令行驱动，执行文件读写、脚本运行、Office/桌面操作、多 Agent 编排等任务。提供五档权限与文件检查点撤销、NDJSON 审计日志、管家视角线程管理、定时任务、本地语义检索与可选隐私脱敏。发布包自带 Node 运行时、零 npm 依赖，解压即可运行，支持纯离线使用。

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

- 128 个原生工具 + 可选 ACC 桌面控制组件 108 个工具，三级审批
- 文件改动检查点、对话回溯与整轮回滚
- 8 套多 Agent 模板、10 种节点角色，按节点难度指派模型
- 支持 Ollama / LM Studio 免密钥本机模型与内网端点，纯离线可用

## 适用场景

- 整理文件夹、合并 Excel、OCR 扫描件、写周报等日常办公事务
- 接内网模型端点，在合规要求下离线处理文档
- 多 Agent 深度调研、代码审计与技术选型
- 定时自动整理文件并生成周报素材

## 场景标签

`AI 助手` `多智能体` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: **如意（Ruyi）** 是一个 clean-room 实现的 Windows 本地 AI 工作台。给它一个能用的模型：Anthropic Messages 或 OpenAI 兼容端点（云端 API、内网 vLLM、本机 Olla
> L149: |**引擎：任意模型端点**|OpenAI 兼容端点（Chat Completions 或 Responses API）与 Anthropic Messages 端点（官方或兼容网关），不内置厂商预设；本机 Ollama / L

## 星数曲线

```mermaid
xychart-beta
    title "wangzhe04/ruyi-workbench-oss 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-12", "2026-12-22"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-23 50 → 2026-12-22 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `16d77e694ae1` · [字段定义](../../DATASET.md)*
