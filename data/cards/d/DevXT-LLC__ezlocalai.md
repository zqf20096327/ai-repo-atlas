# DevXT-LLC/ezlocalai

⭐ 100 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/DevXT-LLC/ezlocalai) · 组织维护

**C++17 本地 AI 推理服务器，提供 OpenAI 风格 API 接口**

ezlocalai 是以 C++17 实现的本地 AI 推理服务器，通过 OpenAI 兼容 HTTP API 提供聊天、视觉、嵌入、语音识别、语音合成、图像/音乐/视频生成与唤醒词训练能力，内部通过原生 llama.cpp 执行 LLM 与嵌入推理，并与独立的 Rust WorkerRouter 配合实现集群路由。本仓库为原 Python 实现的 C++ 重写版本，以 parity_report 工具对照 Python 参考实现追踪功能覆盖；CPU 与 CUDA 两种 Docker 镜像分别提供，CPU 基线要求 AVX2/FMA/F16C，物理多 GPU、AMD GPU 及部分视频功能仍记录为未验证项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 覆盖聊天/视觉/嵌入/STT/TTS/图像/音乐/视频生成
- 通过原生 llama.cpp 执行本地 LLM 与嵌入推理
- CPU 与 CUDA 两套 Docker Compose 部署路径，CPU 基线仅需 AVX2/FMA/F16C
- parity_report 工具对照 Python 参考实现检查功能覆盖并可强制构建失败

## 适用场景

- 在本地部署兼容 OpenAI 接口的推理服务器供应用调用
- 需要语音识别、语音合成、图像/视频生成的本地一体化服务
- 参与 ezlocalai Python 到 C++ 的迁移与功能对齐工作

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ezlocalai is a local AI inference server with an OpenAI-compatible HTTP API:
> L6: LLM and embedding inference through native llama.cpp. It replaces the Python
> L129: - C++17 HTTP server with the ezlocalai/OpenAI-compatible API and router endpoints tracked in `parity_manifest.tsv`

## 星数曲线

```mermaid
xychart-beta
    title "DevXT-LLC/ezlocalai 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 99 --> 101
    line [100, 100]
```

2026-12-04 100 → 2027-01-02 100（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8b3c34675964` · [字段定义](../../DATASET.md)*
