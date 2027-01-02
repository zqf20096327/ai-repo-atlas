# zhengxinlan1995-code/Atelier-Canvas

⭐ 177 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zhengxinlan1995-code/Atelier-Canvas) · 个人维护 · 中文 README

**面向 AIGC 创作者的多模态无限画布桌面创作工作室**

基于 Tauri 2 + React + TypeScript + Three.js 的跨平台桌面应用，将无限节点画布、图像/3D 创作工具箱（PhotoCraft、PSD 工坊、3D 地形编辑器、Spine 实验室等数十项工具）、多渠道 BYOK 模型网关与 MCP 双向编排整合在统一工作台中。用户自行配置官方 API Key、聚合网关或本地模型服务，项目数据以 SQLite 本地持久化，可选云图床。用户通过画布连线编排文本、绘画、视频、音频、3D 生成等节点直接产出创作内容。提供 git clone 源码构建路径，桌面端需 Node.js 与 Rust 工具链。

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

- 无限节点画布支持文本、绘画、视频、音乐、语音、3D 生成等多模态节点连线编排
- 内置数十项创作工具：PhotoCraft 图像编辑、PSD 图层工坊、3D 地形编辑器、像素序列帧流水线等
- BYOK 多渠道网关：官方 API、聚合网关、本地 Ollama/llama.cpp 与通用 HTTP 自定义协议
- 内置 Canvas MCP Server，支持 Codex、Claude、Cursor 等客户端读写画布状态与节点操作

## 适用场景

- 在无限画布上连线编排文本到图像到视频的 AIGC 创作流程
- 游戏美术生产：像素角色、序列帧、3D 地形与 Spine 动画制作
- PSD 设计稿批量出方案并导出 Unity UI 切图
- 通过 MCP 让外部 AI 客户端代为操作画布节点

## 场景标签

`图像生成` `视频生成` `模型网关` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L72: **Atelier Canvas**（Atelier 1.4）是一款基于 **Tauri 2 + React + TypeScript + Three.js** 构建的跨平台桌面端多模态创作工作室。它将**无限节点画布**、**内
> L84: |**多模态节点体系**|文本节点、AI 绘画、AI 视频、AI 音乐、语音合成 / 音色克隆、3D 生成、涂鸦画板、图层融合板、图层分解板、分镜表、视频分析、智能抠图、高清放大节点|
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7891787a364b` · [字段定义](../../DATASET.md)*
