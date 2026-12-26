# neoneo-ai/neo-studio

⭐ 10 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/neoneo-ai/neo-studio) · [官网](https://registry.comfy.org/nodes/comfyui-neo-studio) · 组织维护 · 中文 README

**ComfyUI 插件+桌面应用：一句话生成提示词、图像与多段视频**

以 ComfyUI 插件与 Windows 桌面应用两种形态提供的 AI 绘图与视频导演工作台。功能含提示词增强/生成/反推、Krea2/Qwen Image 生图与参考编辑、MiniMax H3 多段视频导演（时间线拖拽重排）、素材库与配方一键发送到节点、工作流路径修复、ModelScope/Hugging Face 双源模型下载。LLM 支持进程内本地推理、GGUF 本地与云端 API 三种方式；MCP 服务暴露 20 个工具供外部 agent 调用。安装需已有 ComfyUI 及其 Python 环境，产品本身不捆绑 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 safetensors 文本生成模型在 ComfyUI 进程内运行，无需额外依赖
- 内置 DeepSeek、阿里云百炼、Kimi、智谱 GLM、SiliconFlow 云端接入，含连接测试
- H3 多段视频导演支持时间线拖拽重排与单段重新生成
- MCP Server 供 Claude Desktop / Cursor 通过 stdio 调用图像与导演工具

## 适用场景

- 从一句话生成提示词、图像，再编排多段视频成片
- 不配置 LLM 也可管理素材库、下载模型、修复工作流路径
- 把配方与素材一键发送到 ComfyUI 画布节点复用
- 通过 MCP 让外部 agent 调用绘图与导演工具

## 场景标签

`提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **From one sentence to prompt, image, and film**: AI prompt enhancement, image generation and reference editing,
> L47: |Neo Prompt Encoder|Node|Prompt management + AI enhancement; CONDITIONING + text for txt2img → prompts.md|
> L146:  or manual) + optional reference images → queue → IMAGE output. Needs a GPU / VRAM, and the skill must

## 星数曲线

```mermaid
xychart-beta
    title "neoneo-ai/neo-studio 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `4912efb56196` · [字段定义](../../DATASET.md)*
