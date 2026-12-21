# dkackman/diffusers-workflow

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dkackman/diffusers-workflow) · 个人维护

**让 agent 在本地 GPU 上驱动 Diffusers 图像/视频/音频生成的 MCP 服务器与 Web UI**

以任务形式在本机 GPU 上运行 Hugging Face Diffusers 的图像、视频、音频生成，通过 MCP 服务器供 Claude Code 等 agent 客户端调用：agent 选择或撰写工作流（JSON 格式的命名步骤）、校验参数与引用、按本机历史报价 GPU 分钟、执行并取回结果。内置 Web UI 展示工作流、运行记录与输出画廊，支持修改变量重跑与多工作区共享 GPU；每 GPU 一个持久 worker 保持模型常驻。安装器自带 Python 与 torch 构建，支持远程 GPU 与 Docker 镜像部署；多数内置模型为 gated，需在 Hugging Face 申请访问并 hf auth login。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 69 个工具，覆盖工作流目录、pipeline 签名、任务队列、画廊与模型缓存
- validate_workflow 在加载模型前做 schema、引用与真实 pipeline 签名校验，并按本机运行历史报价 GPU 分钟
- 模板覆盖 FLUX/SDXL/Qwen Image、MiniMax/LTX 视频与 TTS、MMAudio、Whisper 转录及 OpenTimelineIO 导出
- 支持 CUDA（NVIDIA）、MPS（Apple Silicon）与 CPU 三种运行后端

## 适用场景

- 让 Claude Code 等 agent 在本地 GPU 上组合并运行 Diffusers 生成任务
- 在浏览器画廊中修改变量、重跑并比较同一工作流的多份输出
- 把笔记本作为客户端，远程连接另一台 GPU 机器上的引擎
- 生成带音乐与旁白的多片段长视频并导出到 DaVinci Resolve

## 场景标签

`图像生成` `语音合成` `语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: diffusers-workflow runs Hugging Face Diffusers
> L9: Claude Code, or any MCP client, picks or writes the workflow, checks what it will
> L32: It is not a ComfyUI replacement for hand-wiring a graph node by node. It is for

## 星数曲线

```mermaid
xychart-beta
    title "dkackman/diffusers-workflow 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `bc321ea32c93` · [字段定义](../../DATASET.md)*
