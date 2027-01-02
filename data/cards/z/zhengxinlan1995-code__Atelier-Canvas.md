# zhengxinlan1995-code/Atelier-Canvas

⭐ 170 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zhengxinlan1995-code/Atelier-Canvas) · 个人维护 · 中文 README

**给创作者的 AI 驱动多模态无限画布桌面工作室**

基于 Tauri 2 + React + TypeScript + Three.js 的跨平台桌面应用，将无限节点画布、图像与 3D 创作工具箱（PhotoCraft、3D 地形编辑器、PSD 工坊、Spine 实验室等数十项工具）、多渠道 AI 模型网关与 MCP 双向编排整合在同一工作台。采用 BYOK 模式：模型服务由用户自配 API Key、聚合网关、本地模型或通用 HTTP 协议。本地优先存储（SQLite、缓存目录，可选 OSS/S3 图床）。需 Node.js 与 Rust 环境编译桌面端，浏览器可预览前端。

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

- 无限节点画布支持文本、绘画、视频、音乐、语音、3D 等多模态节点连线编排
- 内置 84 项图像精修、电商套图、空间设计与游戏美术工具
- 内置 Canvas MCP Server，开放画布读写、PSD 切图、3D 导演台等工具给外部 agent 客户端
- BYOK 开放协议：支持官方 API、聚合网关、本地 Ollama/llama.cpp 与通用 HTTP 自定义协议

## 适用场景

- 在无限画布上完成文本→绘画→视频的多模态连线创作流程
- 批量处理 PSD 图层、游戏像素序列帧与 Spine 动画等设计生产任务
- 通过 MCP 客户端以 agent 方式操作画布节点与切图工具
- 统一管理多厂商 API 密钥与自定义协议通道

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L72: **Atelier Canvas**（Atelier 1.4）是一款基于 **Tauri 2 + React + TypeScript + Three.js** 构建的跨平台桌面端多模态创作工作室。它将**无限节点画布**、**内
> L107: - **对话与推理**：OpenAI、Anthropic Claude、Google Gemini（含官方直连 Gemini 4 / 3.x / Gemma 4 与 Search Grounding）、DeepSeek、Kimi
> L114: - **内置 Canvas MCP Server（`qiaodoumayi-canvas`）**：通过本机 HTTP Bridge + Stdio MCP 协议安全开放画布能力，支持 **Codex、Claude、Cursor、

## 星数曲线

```mermaid
xychart-beta
    title "zhengxinlan1995-code/Atelier-Canvas 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 179
    line [74, 140, 170, 170]
```

2026-12-30 74 → 2027-01-02 170（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `189fadf54c6a` · [字段定义](../../DATASET.md)*
