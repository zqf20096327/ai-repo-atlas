# jdaln/dgx-spark-inference-stack

⭐ 52 · JavaScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/jdaln/dgx-spark-inference-stack) · 个人维护

**DGX Spark 单机 LLM 推理栈：按需启动模型并提供 API**

面向单台 NVIDIA DGX Spark（GB10，128GB 内存）的本地 LLM 服务栈：nginx 网关暴露 OpenAI 兼容 API，请求校验 API key 后由 waker 服务按需启动对应模型容器，模型独占 GPU、闲置 20 分钟后停止，可另驻留一个小型工具模型处理会话标题等轻任务。GPU 被占用时返回 429 并附带释放时间。含 11 个模型的目录、下载权重脚本、测试与基准脚本及安全加固文档。项目自述为业余项目，仅支持单机，双机未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 网关，API key 校验与请求规范化
- 模型按需启动，闲置 20 分钟自动停止，GPU 独占
- 被占用时返回 HTTP 429 并附带占用模型与释放时间
- 支持 chat、streaming 与 tool calls 的测试脚本

## 适用场景

- 在桌面 DGX Spark 上给局域网内应用提供 LLM 服务
- 多个模型按需切换、控制显存占用
- 通过 SSH 端口转发从远程机器访问本地推理网关

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Serves LLMs from one NVIDIA DGX Spark over an OpenAI-compatible API. A model starts on the
> L10: This is a hobby project for a single DGX Spark. Two-node setups are untested.
> L14: An nginx gateway on port `8009` takes every request. A request validator checks the API

## 星数曲线

```mermaid
xychart-beta
    title "jdaln/dgx-spark-inference-stack 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-02 52 → 2026-12-05 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c59baf0d9cce` · [字段定义](../../DATASET.md)*
