# Osmantic/ODS

⭐ 8,326 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Osmantic/ODS) · [官网](https://osmantic.com) · 组织维护

**一条命令在自己硬件上部署本地 AI 服务栈**

ODS 是一个部署脚本系统：安装时检测 GPU、按硬件从模型目录挑选匹配模型并生成凭据，启动已互联的服务（推理、聊天、工作流、搜索），提供 Dashboard 管理模型、服务、GPU 状态。Core 默认含本地推理与聊天（Portal 或 Open WebUI），可选扩展语音/Agent/n8n 工作流、RAG 搜索、ComfyUI 图像生成。支持 Linux、Apple Silicon macOS 与 Windows/WSL2；无本地 GPU 时可通过 LiteLLM 切换云推理。安装源为 main 开发分支，历史 v3.0.0 标签受安全公告影响不被建议部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令部署：检测 GPU、按内存选模型、生成凭据并互联各服务
- 可选扩展：语音/Agent/n8n 工作流、RAG 搜索、ComfyUI 图像生成
- Dashboard 管理模型下载、激活与失败回滚
- Bootstrap 模式先下小模型可聊天，完整模型后台下载

## 适用场景

- 在自有 GPU 机器上搭建不依赖云账号的本地 AI 服务
- 本地运行语音、Agent 自动化与图像生成等扩展功能
- 通过 LiteLLM 网关在无本地 GPU 时使用云推理

## 场景标签

`RAG` `图像生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: ODS (Osmantic Deployment System) sets up a local AI stack with one command. The installer detects your GPU, picks a
> L164: Core supplies inference, model routing, the Dashboard and its API, and the chat interface your host supports. Ever
> L168: |Inference and chat|llama-server (llama.cpp), model-router, LiteLLM, Open WebUI, and vLLM as an alternative engine

## 星数曲线

```mermaid
xychart-beta
    title "Osmantic/ODS 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7870 --> 8364
    line [7911, 7919, 7918, 7920, 7930, 7937, 7971, 7991, 8008, 8053, 8089, 8110, 8131, 8216, 8235, 8250, 8263, 8276, 8285, 8289, 8293, 8302, 8306, 8310, 8315, 8323, 8323]
```

2026-11-25 7,911 → 2026-12-24 8,323（+412）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `76099fb6807f` · [字段定义](../../DATASET.md)*
