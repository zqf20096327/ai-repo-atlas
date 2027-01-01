# zhengxinlan1995-code/Atelier-Canvas

⭐ 170 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zhengxinlan1995-code/Atelier-Canvas) · 个人维护 · 中文 README

**给设计师/创作者的 AI 多模态无限画布桌面工作室**

基于 Tauri 2 + React + TypeScript 的跨平台桌面应用，将无限节点画布、图像与 3D 创作工具箱（PhotoCraft 图像编辑、3D 地形编辑器、PSD 工坊、Spine 动画等数十项工具）、BYOK 多渠道模型网关和 MCP 双向编排整合在统一工作台。模型服务由用户自配 API Key、聚合网关、本地服务或通用 HTTP 协议，数据本地 SQLite 持久化，可选云图床。安装需 Node.js 与 Rust 编译环境。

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

- 无限节点画布支持文本/绘画/视频/音乐/语音/3D 多模态节点连线编排
- 内置数十项创作与游戏美术工具（PhotoCraft、3D 地形、PSD 转 Unity UI、像素序列帧等）
- BYOK 开放网关：官方 API、聚合网关、本地 Ollama/llama.cpp、通用 HTTP 自定义协议
- 内置 Canvas MCP Server，可被 Codex/Claude/Cursor 等客户端调用画布能力

## 适用场景

- 在一张无限画布上完成文本→绘画→视频的多模态连线创作
- 游戏美术生产：像素角色序列帧、3D 地形、Spine 动画与地图拼接
- 用自带密钥统一管理多家模型服务的图像/视频生成工作流
- 通过 MCP 让外部 AI 客户端读取和操作画布节点

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L72: **Atelier Canvas**（Atelier 1.4）是一款基于 **Tauri 2 + React + TypeScript + Three.js** 构建的跨平台桌面端多模态创作工作室。它将**无限节点画布**、**内
> L107: - **对话与推理**：OpenAI、Anthropic Claude、Google Gemini（含官方直连 Gemini 4 / 3.x / Gemma 4 与 Search Grounding）、DeepSeek、Kimi
> L114: - **内置 Canvas MCP Server（`qiaodoumayi-canvas`）**：通过本机 HTTP Bridge + Stdio MCP 协议安全开放画布能力，支持 **Codex、Claude、Cursor、

## 星数曲线

```mermaid
xychart-beta
    title "zhengxinlan1995-code/Atelier-Canvas 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 65 --> 179
    line [74, 140, 170]
```

2026-12-30 74 → 2027-01-01 170（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `80cd3d0d15fe` · [字段定义](../../DATASET.md)*
