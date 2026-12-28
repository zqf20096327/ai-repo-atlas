# jdaln/dgx-spark-inference-stack

⭐ 51 · JavaScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jdaln/dgx-spark-inference-stack) · 个人维护

**在单台 DGX Spark 上以 OpenAI 兼容 API 按需起停 LLM 的推理栈**

面向单台 NVIDIA DGX Spark（GB10）的本地 LLM 服务栈：nginx 网关在 8009 端口接收请求，经 API key 校验与请求规范化后由 waker 按需启动模型容器，首个请求触发加载，闲置 20 分钟自动停止；主模型独占 GPU，冲突时返回 429 并附带释放时间，另可常驻一个小型工具模型处理轻任务。基于 vLLM 的多套镜像构建，含权重下载脚本、测试脚本与 49 个模型目录。作者声明为 hobby 项目，双节点未测试，每月更新一次。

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

- OpenAI 兼容 API 网关，首个请求按需加载模型，闲置 20 分钟自动卸载
- GPU 独占调度：模型冲突时返回 429 并告知释放时间
- 提供 9 套 vLLM 运行时镜像与权重下载/测试工具脚本
- 模型目录含 49 个模型及各自上下文、吞吐与限制

## 适用场景

- 家庭/桌面环境下通过一个端口按需服务多个本地大模型
- 为 Cline、OpenCode、Goose 等编码工具提供本地模型后端
- 在 DGX Spark 上与 ComfyUI 共享 GPU 运行生成任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Serves LLMs from one NVIDIA DGX Spark over an OpenAI-compatible API. A model starts on the
> L14: An nginx gateway on port `8009` takes every request. A request validator checks the API
> L22: - NVIDIA DGX Spark (GB10). Tested on DGX OS 7 (Ubuntu 24.04).

## 星数曲线

```mermaid
xychart-beta
    title "jdaln/dgx-spark-inference-stack 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-28"]
    y-axis "stars" 50 --> 53
    line [52, 51, 51]
```

2026-11-29 52 → 2026-12-28 51（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3e81ce9af365` · [字段定义](../../DATASET.md)*
