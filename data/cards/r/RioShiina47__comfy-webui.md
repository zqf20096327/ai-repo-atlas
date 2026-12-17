# RioShiina47/comfy-webui

⭐ 112 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/RioShiina47/comfy-webui) · [官网](https://huggingface.co/spaces/RioShiina/ImageGen) · 个人维护 · 中文 README

**把 ComfyUI 工作流封装为 UI/语义 API/MCP 工具的多模态生成服务平台**

基于 Gradio 构建的 ComfyUI 前端与服务化平台，通过动态工作流装配 API 与 ComfyUI 后端解耦通信。面向三类接口：图形界面、高层语义 API 与 MCP 工具，将多节点工作流封装为可调用函数，供自动化流程与支持 MCP 的 LLM/Agent 调用。覆盖图像、视频、音频、3D 生成与指令编辑，支持 LoRA、ControlNet、IP-Adapter 等链式注入器动态叠加，服务端自动处理模型下载、加载与 VRAM 管理。声明处于活跃开发期，接口可能持续重构；内置安全防护有限，建议仅在可信局域网环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 矩阵式动态工作流装配：任务维度与模型维度自由组合，支持 LoRA/ControlNet/IP-Adapter 链式注入
- 高层语义 API/MCP 替代低层原子节点 API，8 个 ImageGen 工具加全模态原生 MCP 工具套件
- 自描述发现流程：任务/架构/模型/超参探查→提交执行→异步状态轮询
- 提供 Minimal Mode 与显式对齐模式两种超参策略，服务端透明管理 VRAM

## 适用场景

- 让支持 MCP 的 LLM/Agent 直接调用图像、视频、音频、3D 生成能力
- 把复杂 ComfyUI 工作流封装成简单函数供自动化流程集成
- 在图形界面一站式组合多个生成模型与注入器完成任务

## 场景标签

`图像生成` `多模态` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Comfy web UI is more than a modular frontend for ComfyUI — it is a powerful **Workflow-as-a-Service (WaaS)** platfor
> L45:  - Any LLM or AI Agent supporting the MCP protocol can directly interface with the service for end-to-end full-moda
> L25:  - **Task dimension (`task_type`)**: supports `txt2img`, `img2img`, `Inpaint`, `Outpaint`, `Hires. fix`.

## 星数曲线

```mermaid
xychart-beta
    title "RioShiina47/comfy-webui 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 111 --> 119
    line [117, 118, 112, 112]
```

2026-11-18 117 → 2026-12-17 112（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `502bb0fc6e51` · [字段定义](../../DATASET.md)*
