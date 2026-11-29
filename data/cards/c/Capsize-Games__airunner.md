# Capsize-Games/airunner

⭐ 1,317 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Capsize-Games/airunner) · [官网](https://airunner.art) · 组织维护

**离线推理引擎，供应用运行 LLM 对话/语音/绘画负载**

AI Runner 是由 Capsize LLC 维护的 Apache-2.0 headless 服务，为其他应用提供模型 worker、运行时编排、持久化与 HTTP/WebSocket API；原 Qt 桌面应用和付费桌面商店已退役。仓库划分为 services（守护进程与 FastAPI 路由）、native（构建发布 llama.cpp 与 whisper.cpp sidecar）等包。要求 Python 3.13.3+，Linux CUDA profile 固定 CUDA 12.9 PyTorch 栈；文档明确部分 extras 因 PyPI 发布暂停而无法从公共索引解析，安装存在依赖可用性限制。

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

- 提供模型 worker、运行时编排、持久化与 HTTP/WebSocket API 的 headless 服务
- 构建并发布 llama.cpp 与 whisper.cpp native sidecar
- 支持 Docker Compose 部署与发布镜像（ghcr.io）
- 默认绑定 loopback，对外访问需 AIRUNNER_API_KEY 认证

## 适用场景

- 为应用后端提供本地离线的 LLM/STT/图像生成推理 API
- 隐私场景下自托管语音对话与聊天机器人服务
- 用 systemd 或 Docker Compose 部署推理服务

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L12: AI Runner provides model workers, runtime orchestration, persistence, and HTTP/WebSocket APIs for other application
> L22: |`services/`|Daemon, FastAPI routes, runtime orchestration, downloads, and persistence|
> L25: |`airunner-native`|Builds and publishes the llama.cpp and whisper.cpp sidecars|

## 星数曲线

```mermaid
xychart-beta
    title "Capsize-Games/airunner 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-29"]
    y-axis "stars" 1316 --> 1320
    line [1319, 1318, 1317, 1318, 1319, 1318, 1317, 1317]
```

2026-10-27 1,319 → 2026-11-29 1,317（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `97569d813388` · [字段定义](../../DATASET.md)*
