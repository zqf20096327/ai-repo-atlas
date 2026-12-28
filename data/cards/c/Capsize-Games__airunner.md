# Capsize-Games/airunner

⭐ 1,324 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Capsize-Games/airunner) · 组织维护

**面向其他应用的无头离线推理服务：模型运行时与 HTTP/WebSocket API**

由 Capsize LLC 维护的 Apache-2.0 无头推理服务，为其他应用提供模型 worker、运行时编排、持久化与 HTTP/WebSocket API，覆盖 LLM 聊天、语音转写/合成与图像生成负载；原先的 Qt 桌面应用与付费桌面商店已退役。通过 llama.cpp 与 whisper.cpp 原生 sidecar 运行本地模型，以 Python extras（core/llm-native/stt-native/art-python/tts-python 等）划分服务组件，提供 uv 可编辑安装与 Docker Compose 发布镜像，绑定 127.0.0.1:8080 并默认要求 API key。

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

- 无头服务形态：FastAPI 路由、运行时编排、下载与持久化
- llama.cpp 与 whisper.cpp 原生 sidecar 的构建与发布
- Python 3.13+，ML extras 固定 CUDA 12.9 PyTorch 轮子
- Docker Compose 提供 ghcr.io 发布镜像，默认仅绑定回环地址

## 适用场景

- 为本地桌面或 Web 应用提供自托管的 LLM/语音/图像推理后端
- 在离线或隐私敏感环境中部署模型推理服务
- 通过 systemd 与 Docker Compose 做服务化部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: AI Runner provides model workers, runtime orchestration, persistence, and HTTP/WebSocket APIs for other application
> L22: |`services/`|Daemon, FastAPI routes, runtime orchestration, downloads, and persistence|
> L25: |`airunner-native`|Builds and publishes the llama.cpp and whisper.cpp sidecars|

## 星数曲线

```mermaid
xychart-beta
    title "Capsize-Games/airunner 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 1316 --> 1325
    line [1317, 1318, 1320, 1321, 1322, 1321, 1322, 1323, 1324, 1324]
```

2026-11-29 1,317 → 2026-12-28 1,324（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `05285c063583` · [字段定义](../../DATASET.md)*
