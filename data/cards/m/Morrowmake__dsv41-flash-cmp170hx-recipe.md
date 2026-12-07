# Morrowmake/dsv41-flash-cmp170hx-recipe

⭐ 39 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/Morrowmake/dsv41-flash-cmp170hx-recipe) · 个人维护

**在 4 张 CMP 170HX 上运行 DeepSeek 模型的部署方案**

一个容器化部署方案（recipe）：在四张 NVIDIA CMP 170HX（sm_80）显卡上通过打过补丁的 vLLM 运行 DeepSeek-V4.1-Flash，对外暴露 OpenAI 兼容 API，支持工具调用、推理输出与图像输入。 routed experts 采用 EXL3 2.9 bpw 量化，其余权重保持 FP8/BF16，附带 DSpark 投机解码。以 start.sh 或 Docker Compose 一条命令拉起，自动下载指定 Hugging Face revision 的 checkpoint；仅以容器镜像形式运行。要求 4×64 GiB 显存、约 240 GiB 主机内存、680 GiB 磁盘与 Linux + NVIDIA 驱动 580+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 262K 上下文，OpenAI 兼容 API（工具调用/推理字段/图像）
- tensor-parallel 4 + P2P，EXL3 2.9 bpw routed experts + FP8/BF16 混合权重
- DSpark 投机解码（单用户最多草拟 7 tokens）
- start.sh / docker compose 一条命令部署，断点续传与内核缓存复用

## 适用场景

- 在消费级 Ampere 矿卡 CMP 170HX 上本地部署 DeepSeek-V4.1-Flash 推理服务
- 通过 OpenAI 兼容客户端接入本地大模型 API
- 用 Docker Compose 管理本地推理容器的启动与重启

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: This repository installs and runs **DeepSeek-V4.1-Flash-1017** on **four NVIDIA
> L23: 170HX is Ampere (sm_80). Upstream vLLM with our patch queue and the sm_80
> L26: patches on making it fast and making it repeatable. It runs only as a container

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/dsv41-flash-cmp170hx-recipe 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-12-07"]
    y-axis "stars" 16 --> 41
    line [18, 23, 26, 28, 31, 32, 33, 35, 36, 37, 38, 39]
```

2026-11-02 18 → 2026-12-07 39（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e70e8ecf22b5` · [字段定义](../../DATASET.md)*
