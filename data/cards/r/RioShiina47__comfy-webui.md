# RioShiina47/comfy-webui

⭐ 112 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/RioShiina47/comfy-webui) · [官网](https://huggingface.co/spaces/RioShiina/ImageGen) · 个人维护

**给开发者将 ComfyUI 工作流封装为 API/MCP 工具的服务平台**

基于 Gradio 构建的 ComfyUI Workflow-as-a-Service 平台：将多节点工作流封装为高层语义 API 与 MCP 工具，供 LLM 与 AI Agent 调用，同时提供图形界面。覆盖图像（txt2img/inpaint 等）、视频、音频、3D 生成，支持矩阵式任务×模型组合及 LoRA/ControlNet/IP-Adapter 动态链注入。项目处于活跃开发状态，API 可能重构；面向可信局域网环境，不建议直接暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个图像生成高层语义 MCP 工具，含任务/模型/超参数发现流程
- 矩阵式动态工作流组装：任务维度与模型维度自由组合
- 支持 LoRA、ControlNet、IP-Adapter 等动态链注入
- 覆盖图像、视频、音频、3D 全模态生成 MCP 工具集

## 适用场景

- 把 ComfyUI 复杂工作流暴露成 MCP 工具给 AI Agent 调用
- 在局域网内为团队提供一站式多模态生成界面
- 为 Agent 提供带自动超参数预设的图像生成服务

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: Comfy web UI is more than a modular frontend for ComfyUI — it is a powerful **Workflow-as-a-Service (WaaS)** platfor
> L44:  - The platform exposes complex multi-node workflows as standardized high-level functions via Gradio native APIs an
> L45:  - Any LLM or AI Agent supporting the MCP protocol can directly interface with the service for end-to-end full-moda

## 星数曲线

```mermaid
xychart-beta
    title "RioShiina47/comfy-webui 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 110 --> 119
    line [117, 118, 112, 111, 112, 112]
```

2026-11-28 117 → 2026-12-27 112（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a6a4d334cc15` · [字段定义](../../DATASET.md)*
