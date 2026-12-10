# opensetlabs/openset-llm

⭐ 3,626 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/opensetlabs/openset-llm) · 组织维护

**给无 GPU 的 CPU 用户提供本地 LLM 推理引擎与 OpenAI 兼容服务**

面向普通 x86-64 CPU 的本地 LLM 推理引擎：基于 PrismML 的 llama.cpp fork 加自定义内核与运行时补丁，运行 Qwen3.8-27B 三值模型（5.95 GB 文件），在 8 GB 内存、无 GPU 的机器上提供 OpenAI 兼容 API 与本地聊天页面。支持投机解码、多请求并发、Docker 镜像与源码构建；要求 AVX-512 或 AVX2，仅支持 Linux/WSL2。README 给出与 ik_llama.cpp、PrismML llama.cpp 的对比基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 GB 内存、无 GPU 的 x86 机器上运行 27B 三值模型
- 提供 OpenAI 兼容 API（/v1），现有客户端与 agent 无需改动
- 一键安装脚本，无需 clone 与编译；每版提供预构建引擎与容器镜像
- 支持 AVX-512 与 AVX2（256-bit 内核）两类 CPU 路径

## 适用场景

- 在没有 GPU 的旧电脑或小型云主机上本地运行大模型
- 为本地 agent 与客户端提供 OpenAI 兼容 API
- 离线环境下做本地文本生成，无按 token 计费

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15:  API: OpenAI-compatible
> L62: openset-llm is an inference engine for ordinary CPUs; more models and more hardware will follow. Today it runs
> L64: (5.95 GB), on x86 CPUs: fastest with AVX-512, and on our 256-bit kernels where the CPU only has AVX2. It is a set o

## 星数曲线

```mermaid
xychart-beta
    title "opensetlabs/openset-llm 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 482 --> 3911
    line [767, 1726, 2181, 2310, 2561, 2936, 3132, 3284, 3423, 3481, 3541, 3565, 3626]
```

2026-11-26 767 → 2026-12-10 3,626（+2,859）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `431ed153cde3` · [字段定义](../../DATASET.md)*
