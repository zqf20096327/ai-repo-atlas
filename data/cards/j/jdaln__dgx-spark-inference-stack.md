# jdaln/dgx-spark-inference-stack

⭐ 52 · JavaScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/jdaln/dgx-spark-inference-stack) · 个人维护

**DGX Spark 单机 LLM 推理栈：按需启停模型并提供 OpenAI 兼容 API**

面向单台 NVIDIA DGX Spark（GB10）的本地 LLM 推理编排栈：nginx 网关统一接收请求，验证 API key 后由 waker 服务按需启动对应模型容器，模型独占 GPU、闲置 20 分钟后自动停止，可保留一个小型工具模型常驻处理会话标题等轻任务；GPU 被占用时返回 HTTP 429 并附带释放时间。内置 13 个模型目录，提供权重下载、镜像构建、测试与压测脚本。依赖 Docker Compose、NVIDIA Container Toolkit 及 NGC 账号获取基础镜像。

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

- OpenAI 兼容 API 网关（127.0.0.1:8009），按需启动模型、闲置 20 分钟自动停止
- GPU 独占调度：占用时返回 HTTP 429 及模型释放时间
- 13 个模型目录，四个本地构建的 vLLM 运行时镜像
- 提供 chat/stream/tool call 测试脚本与 ComfyUI 共享 GPU 共存文档

## 适用场景

- 在桌面 DGX Spark 上通过统一 API 端点服务多个本地 LLM
- 按需加载模型以节省显存与内存
- 通过 SSH 端口转发安全地从局域网其他机器访问本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Serves LLMs from one NVIDIA DGX Spark over an OpenAI-compatible API. A model starts on the
> L14: An nginx gateway on port `8009` takes every request. A request validator checks the API
> L22: - NVIDIA DGX Spark (GB10). Tested on DGX OS 7 (Ubuntu 24.04).

## 星数曲线

```mermaid
xychart-beta
    title "jdaln/dgx-spark-inference-stack 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-06 52 → 2026-12-06 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `337a539efe5b` · [字段定义](../../DATASET.md)*
