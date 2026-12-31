# BTekV4/comfyui-imagine

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/BTekV4/comfyui-imagine) · [官网](https://github.com/BTekV4/comfyui-imagine#readme) · 个人维护

**本地运行的 ComfyUI 工作室：一句话生成图像与视频**

面向 ComfyUI 的本地桌面工作室：聊天界面把用户描述转成对应的 ComfyUI 图，通过 HTTP API 调用 ComfyUI 渲染，并提供任务队列、画布、作品库与图像/视频配方（图生视频、角色替换、重打光、循环动画、音乐、变声、超分）。文本与视觉工作走任意 OpenAI 兼容的 chat-completions 端点；权重不随仓库分发，首次使用按需经确认后从 Hugging Face 下载。另有 MCP 服务器把项目、文件与任务暴露为工具。提供 Windows/Linux/macOS 安装包，Node 与 ffmpeg 内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天驱动 ComfyUI 工作流，任务队列支持取消与重启续跑
- 超过 6 秒的视频以链式场景渲染，逐场景检查点可断点续渲
- 内置 16 个模板表单与照片查看工具（Segments、笔刷编辑、抠图、超分）
- MCP 服务器暴露项目/文件/任务给 MCP 客户端

## 适用场景

- 本地一句话生成和编辑图片、生成视频与音乐
- 给视频换角色、改对象、重打光等现成配方操作
- 在工作室里管理生成任务的队列与作品库

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A local studio for ComfyUI: describe what you want, get images, edits and videos.
> L25: It is a single Node process plus a React interface. It talks to ComfyUI over its
> L202: (Ollama, vLLM, LM Studio, llama.cpp, a hosted API): the model writes the

## 星数曲线

```mermaid
xychart-beta
    title "BTekV4/comfyui-imagine 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `957d51a648d4` · [字段定义](../../DATASET.md)*
