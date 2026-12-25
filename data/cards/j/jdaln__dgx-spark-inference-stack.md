# jdaln/dgx-spark-inference-stack

⭐ 51 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/jdaln/dgx-spark-inference-stack) · 个人维护

**DGX Spark 单机的本地 LLM 推理栈：OpenAI 兼容 API 按需起停模型**

面向单台 NVIDIA DGX Spark（GB10）的 LLM 推理部署栈，基于 vLLM 镜像与 docker compose 组成 nginx 网关、请求校验、waker 三个服务；首个请求触发对应模型容器启动并独占 GPU，空闲 20 分钟后停止，另可保留一个小型常驻辅助模型。网关仅监听本机 8009 端口，带 API key 校验、模型占用时返回 HTTP 429 及释放时间，收录 37 个模型的权重下载与镜像构建流程。作者声明为个人爱好项目，每月更新，双节点配置未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API 网关，模型按请求懒启动、空闲 20 分钟自动停止
- GPU 被占用时返回 HTTP 429 并附带释放模型与时间
- 收录 37 个模型的权重下载脚本与 6 个运行时镜像构建
- 通过 seccomp 配置容器加固与 SSH 端口转发远程访问

## 适用场景

- 在桌面 DGX Spark 上通过统一 API 服务多个本地模型
- 按需运行大模型并自动释放显存给其他负载
- 与 ComfyUI 共享 GPU 的本地推理环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Serves LLMs from one NVIDIA DGX Spark over an OpenAI-compatible API. A model starts on the
> L14: An nginx gateway on port `8009` takes every request. A request validator checks the API
> L153: - **local-inference-lab**: the vLLM and FlashInfer forks

## 星数曲线

```mermaid
xychart-beta
    title "jdaln/dgx-spark-inference-stack 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-25"]
    y-axis "stars" 50 --> 53
    line [52, 51, 51]
```

2026-11-26 52 → 2026-12-25 51（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0c879e64c5ec` · [字段定义](../../DATASET.md)*
