# M0yuii/comfy-agent-canvas

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/M0yuii/comfy-agent-canvas) · 个人维护 · 中文 README

**给主人和 AI 伴侣共用的零依赖本地 ComfyUI 极简画板与 MCP 服务**

基于 Python 标准库零依赖实现的 ComfyUI 前端套件，包含本地网页画板、MCP Server、WhaleLife 插件与 Agent Skill 四种形态。网页端自动扫描本地 Checkpoint/UNET/LoRA，支持多 LoRA 混搭、图生图、2K 放大与共享画廊；MCP 侧暴露画图、列模型、画廊、状态查询四个工具，供 Claude Desktop、Cursor 等 MCP 客户端调用。可静默自动拉起 ComfyUI，需本机已部署 ComfyUI 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python 标准库零依赖，Pillow 为可选加速项
- 内置一键生成各家 AI 客户端的 MCP 接入配置
- 三种工作流兼容：Checkpoint、分离式 UNET、自定义 API 工作流（含视频）
- ComfyUI 静默自动拉起，画图请求触发后台唤醒

## 适用场景

- 本地浏览器画板直接文生图、改图、逛画廊
- 让 Claude/Cursor 等 AI 客户端通过 MCP 调用本地 ComfyUI 画图
- 配置多个只读伙伴画库供 AI 互相浏览作品

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 既是一个**开箱即用的高颜值极简本地网页画板**（主人点点鼠标就能画图、叠 LoRA、改图、逛画廊），也是一个**通用 MCP Server + WhaleLife 插件 + Agent Skill**（兼容 Antigravity
> L11: - **纯 Python 标准库零依赖**：只需 Python 3.10+，无需 `pip install` 一堆包（装了 Pillow 会自动启用 WebP 缩略图加速，没装也能零报错优雅运行）。

## 星数曲线

```mermaid
xychart-beta
    title "M0yuii/comfy-agent-canvas 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `66500e7fcb0d` · [字段定义](../../DATASET.md)*
