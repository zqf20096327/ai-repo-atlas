# daishuge/qwen4-8gb-local-chat

⭐ 7 · HTML · MIT · 推送 2026-12-08 · [GitHub](https://github.com/daishuge/qwen4-8gb-local-chat) · 个人维护 · 中文 README

**在 8GB 显存笔记本上运行 Qwen4-35B-A3B 的本地聊天服务**

一个本地部署教程式项目：通过 Atomic Chat 的 atomic-engine 在 8GB 显存笔记本 GPU 上运行 31GB 的 Qwen4-35B-A3B 量化模型（MoE，每 token 激活约 3B 参数，专家按需放入显存/内存/硬盘）。核心技巧是调用 core 守护进程的硬件覆盖接口，把显卡 compute capability 报成 12.0 以绕过引擎清单仅列 sm_120 的安装限制。提供单文件 Python 服务端（仅标准库），输出本地聊天网页（含 GPU 状态）和 OpenAI 兼容 /v1 接口，可选 llama.cpp 看图模式。仅限 Windows + NVIDIA，只在 RTX 4060 Laptop 验证过；中断请求可能残留、无鉴权仅限本机监听。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8GB 显存运行 31GB GGUF 模型，实测 44–57 tok/s（RTX 4060 Laptop）
- 通过硬件覆盖 API 将显卡报为 sm_120 以安装引擎
- OpenAI 兼容 /v1 接口，透传流式、工具调用、reasoning_effort
- 可选 llama.cpp + mmproj 看图模式，同一时间单引擎占显存

## 适用场景

- 低显存笔记本上本地运行大 MoE 模型聊天
- 给本地模型配一个 OpenAI 兼容接口供脚本/客户端调用
- 本地视觉问答（llama.cpp 看图模式）

## 场景标签

`教程课程` `推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: > **English summary.** Run Qwen4-35B-A3B (AD-IQ3_S, 31 GB) on an 8 GB laptop GPU at 44–57 tok/s with Atomic Chat's a
> L13: - **一个文件的服务端**：`server.py` 只用 Python 标准库，负责启动守护进程、做显卡覆盖、加载模型、提供网页和 `/v1` 接口。
> L103: Base URL : http://127.0.0.1:8790/v1

## 星数曲线

```mermaid
xychart-beta
    title "daishuge/qwen4-8gb-local-chat 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-25"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-10 5 → 2026-12-25 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f4ab9d4e5aa0` · [字段定义](../../DATASET.md)*
