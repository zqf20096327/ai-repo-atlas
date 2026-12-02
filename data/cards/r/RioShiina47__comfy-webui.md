# RioShiina47/comfy-webui

⭐ 117 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/RioShiina47/comfy-webui) · [官网](https://huggingface.co/spaces/RioShiina/ImageGen) · 个人维护

**将 ComfyUI 工作流封装为 Gradio UI、语义 API 与 MCP 工具的生成平台**

基于 Gradio 构建的 ComfyUI 前端与 Workflow-as-a-Service 平台，通过动态工作流组装 API 与 ComfyUI 后端解耦通信。图像生成采用矩阵式任务维度×模型维度组装机制，支持 LoRA/ControlNet/IP-Adapter 等链式注入器；并提供面向 MCP 协议的高层语义工具（图像 8 个、3D/音频/视频 10 个），供支持 MCP 的 LLM 与 Agent 直接调用。README 声明项目处于活跃开发状态，内置安全防护有限，建议部署于可信局域网。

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

- 矩阵式动态工作流组装：任务类型与模型族自由组合成数十种基础生成模式
- 8 个图像生成高层语义 MCP 工具，含任务/架构/模型发现与异步状态轮询
- 覆盖 3D（TRELLIS.2/Hunyuan3D-2）、音乐（MiniMax Music-3）、视频（MiniMax-H3/LTX-2.5）的全模态 MCP 工具
- LoRA/ControlNet/IP-Adapter/VAE 等链式注入器支持动态堆叠

## 适用场景

- 把复杂 ComfyUI 多节点工作流封装成简单可调用的语义函数供自动化集成
- 让支持 MCP 的 AI Agent 自主发现并调用全模态生成能力
- 在图形界面中一站式组合模型、LoRA、ControlNet 进行图像生成与编辑

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Comfy web UI is more than a modular frontend for ComfyUI — it is a powerful **Workflow-as-a-Service (WaaS)** platfor
> L43: - **🤖 High-Level Semantic API / MCP — Workflow-as-a-Service (WaaS)** **Live MCP Endpoint** 🔗
> L45:  - Any LLM or AI Agent supporting the MCP protocol can directly interface with the service for end-to-end full-moda

## 星数曲线

```mermaid
xychart-beta
    title "RioShiina47/comfy-webui 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 114 --> 118
    line [117, 115, 117, 117]
```

2026-10-30 117 → 2026-12-02 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `605b4a6c5239` · [字段定义](../../DATASET.md)*
