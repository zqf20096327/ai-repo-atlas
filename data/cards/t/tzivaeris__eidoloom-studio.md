# tzivaeris/eidoloom-studio

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/tzivaeris/eidoloom-studio) · 个人维护

**浏览器中的 AI agent 运行框架：接本地模型、先问后做**

一个带代码编辑器的浏览器端 AI agent 框架（harness）：包含规划与工具调用循环、审批与撤销、上下文管理、每次编辑后的检查。模型由用户自备且可更换，通过 OpenAI chat API 网关接入 Ollama、llama.cpp、vLLM、LM Studio、Strata 等，默认不发送数据到云端。服务器为仅用标准库的单个 Python 文件，通过 systemd 服务运行；支持 Docker 按文件夹沙箱、多用户空间、Windows/Linux 本地文件夹（经 helper）、手机访问，以及可一键安装的可选工具（图片/视频/语音/音乐/3D 等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 循环、工具调用、审批与撤销、编辑后检查的完整 harness
- 模型可更换：经 chat API 网关接入 Ollama/llama.cpp/vLLM/LM Studio/Strata
- 按文件夹的 Docker 沙箱，可控网络开关
- 可选工具一键安装：ComfyUI 图片、Wan 2.2 视频、Blender 3D、多引擎音频

## 适用场景

- 用本地模型在浏览器里跑一个会改代码、能撤销的 agent
- 团队共享一台服务器上的模型与项目文件夹
- 让 agent 生成图片、语音、音乐、视频、3D 等媒体资产

## 场景标签

`Agent 框架` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18: Eidoloom Studio is an AI agent harness with a code editor around it, in your browser. The harness is everything tha
> L68:  Your browser talks to studio.py over HTTPS. Inside studio.py is the harness: the agent loop, tools, approvals, und

## 星数曲线

```mermaid
xychart-beta
    title "tzivaeris/eidoloom-studio 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d664490f005f` · [字段定义](../../DATASET.md)*
