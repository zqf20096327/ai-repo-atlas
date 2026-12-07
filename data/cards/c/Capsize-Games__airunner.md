# Capsize-Games/airunner

⭐ 1,321 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Capsize-Games/airunner) · 组织维护

**面向应用的离线推理服务：LLM对话、绘图、语音与工作流**

本仓库是无头（headless）推理服务，提供模型 worker、运行时编排、持久化与 HTTP/WebSocket API，供其他应用接入；Qt 桌面应用与付费桌面商店已退役。仓库内含 services（FastAPI 路由与守护进程）、native（llama.cpp 与 whisper.cpp sidecar 构建发布）等包。安装依赖 Python 3.13+，Linux CUDA profile 固定 CUDA 12.9 PyTorch；部分 extras 因 PyPI 发布暂停需从 GitHub release wheel 或 Docker Compose 获取。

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

- 提供 LLM、STT、art、TTS 的 headless 运行时 extras 聚合
- llama.cpp 与 whisper.cpp 以原生 sidecar 形式构建发布
- Docker Compose 提供开发与发布镜像两种构建方式
- 非回环地址绑定默认要求 AIRUNNER_API_KEY 认证

## 适用场景

- 为本地应用提供离线的 LLM 对话与语音服务后端
- 在内网隔离环境中部署推理 API 服务
- 通过 sidecar 运行本地语音识别与 TTS 能力

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L12: AI Runner provides model workers, runtime orchestration, persistence, and HTTP/WebSocket APIs for other application
> L22: |`services/`|Daemon, FastAPI routes, runtime orchestration, downloads, and persistence|
> L25: |`airunner-native`|Builds and publishes the llama.cpp and whisper.cpp sidecars|

## 星数曲线

```mermaid
xychart-beta
    title "Capsize-Games/airunner 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1316 --> 1322
    line [1319, 1318, 1317, 1318, 1319, 1318, 1317, 1318, 1320, 1321, 1321]
```

2026-11-07 1,319 → 2026-12-07 1,321（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `88db96cf73fc` · [字段定义](../../DATASET.md)*
