# DayuanJiang/next-ai-draw-io

⭐ 37,710 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/DayuanJiang/next-ai-draw-io) · [官网](https://next-ai-drawio.jiang.jp/) · 个人维护 · 中文 README

**通过对话生成与编辑 draw.io 图表的工具，含 MCP 服务器**

用户用一句话描述图表，AI 在真实 draw.io 画布上绘制，可手动编辑或选中形状让 AI 局部修改；每次 AI 修改生成版本卡，可对比、恢复、撤销，导出为 .drawio/.png/.svg。支持上传截图、草图、PDF、Markdown 等文件生成图表。提供 Web 应用、Windows/macOS/Linux 桌面应用，以及供 Claude Code、Cursor、VS Code 等 agent 调用的 MCP 服务器。支持 24 家模型提供商，API key 由用户在浏览器端输入、留在本机。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 19,69 位贡献者
- 涨星:近 1 天 **+31**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 152,101(19 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 一句话描述生成架构图/流程图/时序图，内置 AWS/Azure/GCP/Kubernetes 图标库
- 每次 AI 修改为版本卡，可对比、恢复，画布 Ctrl+Z 可撤销 AI 修改
- MCP 服务器使 Claude Desktop/Cursor/VS Code 等 agent 直接绘图，可读取 Terraform/CDK/CloudFormation 文件
- 支持 24 家模型提供商，含 OpenAI 兼容预设与本地模型

## 适用场景

- 用自然语言快速生成 AWS 或 Kubernetes 架构图
- 上传截图或 PDF 让 AI 重绘为可编辑图表
- 在 Claude Code/Cursor 中通过 MCP 让 agent 画图
- 本地部署或离线内网环境自托管绘图服务

## 场景标签

 · 领域:开发者工具/图表生成

## 证据(README 行号)

> L16: Describe a diagram in a sentence and the AI draws it on a real draw.io canvas. Edit it by hand like any draw.io fil
> L18: Available as a web app, a desktop app for Windows, macOS and Linux, and an MCP server for AI agents such as Claude 
> L166: 24 providers are supported: AWS Bedrock (default), OpenAI, Anthropic, Google AI, Google Vertex AI, Azure OpenAI, O

## 星数曲线

```mermaid
xychart-beta
    title "DayuanJiang/next-ai-draw-io 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 37146 --> 37761
    line [37197, 37216, 37223, 37241, 37266, 37304, 37339, 37360, 37370, 37386, 37430, 37476, 37508, 37517, 37525, 37541, 37567, 37583, 37614, 37623, 37630, 37639, 37652, 37669, 37684, 37698, 37710]
```

2026-11-27 37,197 → 2026-12-26 37,710（+513）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4f7d0fc7ccfc` · [字段定义](../../DATASET.md)*
