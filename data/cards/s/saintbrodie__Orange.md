# saintbrodie/Orange

⭐ 23 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/saintbrodie/Orange) · 个人维护

**简化 ComfyUI 的本地媒体生成前端，用户无需接触节点图**

面向 ComfyUI 与云端 API 的本地优先媒体生成前端：将完成的 ComfyUI 工作流与 API 模型封装为带提示词、参考图、宽高比等少量控件的工具，隐藏节点图与后端细节。支持图像生成、编辑、放大、视频、音频与文本工作流，凭据保存在服务端、结果本地存储。提供 Local/Open LAN/Team 三种访问模式，Team 模式含角色、OIDC SSO、团队工具策略与 API 预算。通过 Pinokio 一键安装或克隆仓库用 Python 3 运行，需已有 ComfyUI 实例或云端凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ComfyUI 工作流封装为仅含必要控件的生成工具
- 支持 Google、OpenAI、OpenRouter、Venice、xAI、Runway、fal.ai 等云端生成通道，凭据服务端保存
- Open LAN/Team 多人模式：角色权限、OIDC SSO、月度 API 预算、生成历史管理
- 本地或云端 LLM 提示词增强（含 Gemma、Ollama/LM Studio/llama.cpp）

## 适用场景

- 为不熟悉节点图的家庭成员或同事提供简单的 AI 图像生成界面
- 团队共享一套 ComfyUI 后端并按角色分配可用工具与预算
- 将已有 ComfyUI 工作流发布为局域网内可用的生成工具

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Orange is a small, local-first media generation frontend for **ComfyUI and cloud APIs**. It turns finished workflows
> L15: - **Bring your own workflows.** Orange works with image generation, editing, upscaling, video, audio, and text work

## 星数曲线

```mermaid
xychart-beta
    title "saintbrodie/Orange 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-19", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cb8e3fc29bab` · [字段定义](../../DATASET.md)*
