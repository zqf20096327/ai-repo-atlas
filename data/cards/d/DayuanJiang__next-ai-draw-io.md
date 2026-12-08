# DayuanJiang/next-ai-draw-io

⭐ 37,386 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/DayuanJiang/next-ai-draw-io) · [官网](https://next-ai-drawio.jiang.jp/) · 个人维护 · 中文 README

**用对话生成和编辑 draw.io 图表的工具，支持 Web/桌面/MCP**

基于 draw.io 画布的 AI 绘图应用：用户用一句话描述即可生成架构图、流程图、时序图等，AI 修改流式呈现于画布并以版本卡片形式可比较、恢复、撤销，可导出 .drawio/.png/.svg。支持上传截图、草图、PDF、Markdown 等由 AI 重绘。提供 Web 应用、Windows/macOS/Linux 桌面应用，以及 MCP server 供 Claude Code、Cursor、VS Code 等 agent 客户端调用。支持 25 家模型服务商，API key 存于用户浏览器或本地环境变量。可自托管（npm 源码运行、Docker、Vercel 等）。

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

- AI 修改以版本卡片呈现，可比较、恢复，Ctrl+Z 一键撤销
- 内置 AWS/Azure/GCP/Kubernetes 图标库，支持流式动画连接线
- 提供 MCP server，AI agent 可在浏览器中实时绘制图表
- 支持 25 家模型服务商及 OpenAI 兼容自定义接入点，含管理面板

## 适用场景

- 用一句话描述生成 AWS 架构图并手动继续编辑
- 让 Claude Code/Cursor 等 agent 通过 MCP 直接画出流程图
- 上传草图或截图让 AI 重绘成可编辑的 draw.io 文件
- 内网离线环境下自托管部署给团队使用

## 场景标签

 · 领域:开发工具/图表绘制

## 证据(README 行号)

> L16: Describe a diagram in a sentence and the AI draws it on a real draw.io canvas. Edit it by hand like any draw.io fil
> L37: - 25 model providers, including an OpenAI-compatible preset for any other URL; enter your own API key in the browse

## 星数曲线

```mermaid
xychart-beta
    title "DayuanJiang/next-ai-draw-io 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 36732 --> 37445
    line [36791, 36865, 36882, 36912, 36933, 36953, 36968, 36998, 37024, 37052, 37074, 37093, 37104, 37123, 37143, 37183, 37197, 37216, 37223, 37241, 37266, 37304, 37339, 37360, 37370, 37386, 37386]
```

2026-11-08 36,791 → 2026-12-08 37,386（+595）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `671c6dc67ca6` · [字段定义](../../DATASET.md)*
