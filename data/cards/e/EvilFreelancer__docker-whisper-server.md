# EvilFreelancer/docker-whisper-server

⭐ 31 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EvilFreelancer/docker-whisper-server) · 个人维护

**用 Docker 部署 whisper.cpp 语音转录服务，提供 OpenAI 兼容 API**

将 whisper.cpp server 封装为多阶段构建的 Docker 镜像，提供兼容 OpenAI 客户端的 HTTP 转录/翻译 API，并附带一个路由服务器，可在多个 whisper.cpp 容器间分发音频请求、按 GPU 负载做负载均衡。模型与量化等级通过环境变量配置，Swagger UI 展示端点文档。要求 NVIDIA GPU（>=GTX 10xx）与 CUDA >=12.5、Docker、Docker Compose 及 Nvidia Docker Runtime；另提供 Intel Arc（SYCL）镜像的 compose 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供兼容 OpenAI 客户端的 /audio/transcriptions、/audio/translations、/models 端点
- 路由服务器在多个 whisper.cpp 容器间按 GPU 负载均衡请求
- 两阶段 Docker 构建：NVIDIA CUDA 镜像内编译 server 与 quantize 二进制
- 提供 Intel Arc（ggml-sycl）镜像示例与量化等级（q2_k–q8_0）配置

## 适用场景

- 自托管语音转录 API，替代调用外部转录服务
- 让现有 OpenAI SDK 客户端直接接入本地 whisper.cpp 服务
- 多 GPU 机器上部署多个 whisper 实例做请求分发

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Whisper.cpp HTTP-сервер для автоматического распознавания речи (ASR), предоставляющий API, совместимое с
> L7: эффективного развертывания и маршрутизации запросов между несколькими Docker-контейнерами, основанными
> L16: Docker-контейнер для Whisper.cpp собирается в две стадии, сначала берётся базовый

## 星数曲线

```mermaid
xychart-beta
    title "EvilFreelancer/docker-whisper-server 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2027-01-01"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-02 30 → 2027-01-01 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f9a3af6b3ad8` · [字段定义](../../DATASET.md)*
