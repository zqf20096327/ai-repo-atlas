# zhengxinlan1995-code/Atelier-Canvas

⭐ 140 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zhengxinlan1995-code/Atelier-Canvas) · 个人维护 · 中文 README

**面向 AIGC 创作者的 AI 无限画布桌面创作工作室**

基于 Tauri 2 + React + TypeScript 构建的跨平台桌面应用，整合无限节点画布、图像/3D/PSD/像素动画等创作工具箱、多厂商模型接入网关与 MCP 双向编排。用户自带 API Key 接入对话、图像、视频、音频与 3D 生成模型，画布节点连线组装参考素材，本地 SQLite 持久化项目，可选 OSS/S3 图床。需 Node.js 与 Rust 环境编译，模型服务均需用户自行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无限节点画布支持文本/绘画/视频/音乐/3D 等多模态节点连线编排
- BYOK 多渠道模型网关：OpenAI、Claude、Gemini、DeepSeek、本地 Ollama/llama.cpp、ComfyUI 及通用 HTTP 自定义协议
- 内置 Canvas MCP Server，支持 Claude、Cursor 等客户端读取与操作画布节点
- 内置 PhotoCraft 图像编辑、3D 地形编辑器、PSD 转 Unity UI、Spine 动画实验室等专项工具

## 适用场景

- 在一张无限画布上编排文生图、图生视频的多模态工作流
- 电商套图、PSD 批量出方案、游戏像素角色等设计生产
- 通过 MCP 客户端让外部 Agent 操作画布节点与图像
- 统一管理多家模型服务的 API Key 与自定义 HTTP 协议接入

## 场景标签

`图像生成` `视频生成` `模型网关` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L64: **Atelier Canvas**（Atelier 1.4）是一款基于 **Tauri 2 + React + TypeScript + Three.js** 构建的跨平台桌面端多模态创作工作室。它将**无限节点画布**、**内
> L99: - **对话与推理**：OpenAI、Anthropic Claude、Google Gemini、DeepSeek、Kimi、GLM、Qwen、Grok、Xiaomi MiMo、OpenRouter、Runware、Runnin
> L124: - **Rust** >= 1.77.2（桌面端 Tauri 编译需要，可通过 rustup 安装）

## 星数曲线

```mermaid
xychart-beta
    title "zhengxinlan1995-code/Atelier-Canvas 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 68 --> 146
    line [74, 140]
```

2026-12-30 74 → 2026-12-31 140（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `866595c457f3` · [字段定义](../../DATASET.md)*
