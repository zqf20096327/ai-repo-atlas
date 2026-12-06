# Capsize-Games/airunner

⭐ 1,321 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Capsize-Games/airunner) · 组织维护

**为应用提供离线模型运行编排的 headless 服务**

AI Runner 提供 model workers、运行时编排、持久化与 HTTP/WebSocket API，供其他应用程序使用；本仓库为 headless 服务，原 Qt 桌面应用已停用。由 Capsize LLC 维护，Apache-2.0 许可。组织为 services（FastAPI 守护进程与编排）、native（构建 llama.cpp 与 whisper.cpp sidecar）等包；要求 Python 3.13.3+，Linux CUDA 配置锁定 CUDA 12.9 PyTorch；部分 extras 因依赖 PyPI 发布暂停而不可解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供模型 workers、运行时编排、持久化与 HTTP/WebSocket API 的 headless 服务
- native 包构建并发布 llama.cpp 与 whisper.cpp sidecar
- 提供 Docker Compose 构建与 ghcr.io 发布镜像两种运行方式
- 非回环地址绑定需 AIRUNNER_API_KEY 认证

## 适用场景

- 为聊天机器人、语音对话、图像生成类应用提供后端推理服务
- 以 headless 方式在服务器或容器中部署模型运行时
- 离线环境下运行 LLM、STT、TTS 与图像生成工作负载

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L12: AI Runner provides model workers, runtime orchestration, persistence, and HTTP/WebSocket APIs for other application
> L22: |`services/`|Daemon, FastAPI routes, runtime orchestration, downloads, and persistence|

## 星数曲线

```mermaid
xychart-beta
    title "Capsize-Games/airunner 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1316 --> 1322
    line [1319, 1318, 1317, 1318, 1319, 1318, 1317, 1318, 1320, 1321, 1321]
```

2026-11-06 1,319 → 2026-12-06 1,321（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0b7f2c6f2ef2` · [字段定义](../../DATASET.md)*
