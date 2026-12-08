# IvenKooLab/comfy-agent

⭐ 35 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/IvenKooLab/comfy-agent) · [官网](https://github.com/IvenKooLab/comfy-agent/releases/latest) · 个人维护 · 中文 README

**本地 AI 短剧创作台：桌面窗口管理 ComfyUI 生图生视频**

本地优先的桌面 AI 创作台，通过原生窗口（pywebview/WebView2）管理本机 ComfyUI：中文提示词自动增强为英文后调用 Flux/H3 等工作流生图生视频，提供画廊、600+ 官方模板库、SVG 可视化工作流编辑、模型断点续传下载、任务队列、分集脚本到成片拼接的短剧产线（含镜头预检门禁）以及 Obsidian 知识库。后端纯 Python 标准库、前端原生 JS；需本机 ComfyUI 运行于 127.0.0.1:8188，另内置 MCP 服务器供外部 Agent 调用。Windows 安装包从 Releases 获取，源码模式用 python 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个功能页覆盖创作、画廊、模板、工作流、模型管理、产线、启动器、知识库等
- 短剧产线：分集脚本解析→镜头清单→批量排队→拼接成片，含 18 条出片前门禁规则
- 内置零依赖 MCP 服务器（stdio + JSON-RPC 2.0），暴露 query_status/submit_generation 等 4 个工具
- 中文输入自动增强为英文提示词（GLM 精修，MyMemory 兜底）

## 适用场景

- 用中文提示词在本地显卡上批量生图生视频做短剧
- 一键下载模型与 ComfyUI 官方模板并可视化管理工作流
- 把本地 ComfyUI 能力通过 MCP 接入 Claude Desktop/Cursor 等外部 Agent
- 分集脚本到成片拼接的短剧批量生产与镜头质量预检

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: 本地优先的 AI 创作台：一个原生窗口管理你的 ComfyUI —— 中文提示词生图/生视频、成果画廊、可视化工作流、600+ 模板库、模型管理、任务队列、产线批次、Obsidian 知识库、硬件监控。
> L21: - 🎨 **创作**：中文输入自动增强为英文提示词（GLM 精修，MyMemory 兜底）→ Flux / **MOSS-Image** / **FLUX 3 Klein**（2026-10 双新开源，已内置）生图 / H3 W4
> L44: ## MCP Server（外部 Agent 接入）

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/comfy-agent 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-26", "2026-12-08"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-08 31 → 2026-12-08 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ff6b2f26ba54` · [字段定义](../../DATASET.md)*
