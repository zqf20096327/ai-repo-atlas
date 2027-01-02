# davide-troiani/moeshift

⭐ 236 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/davide-troiani/moeshift) · 个人维护

**Apple Silicon 上用 SSD 流式加载 MoE 大模型的本地推理引擎**

面向 Apple Silicon Mac 的 SSD 流式推理引擎：按需加载 Mixture-of-Experts 模型的专家权重，以较低峰值内存运行超过物理内存的 GGUF 模型，并启动 localhost 服务器提供 OpenAI 兼容 API。首次启动有模型选择向导（3 个预设），通过 Homebrew 安装。README 以自测基准（与 BigMoeOnEdge、Splash 的对比表）呈现性能数据，未给出独立复现结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按需加载专家权重的 SSD 流式推理
- 启动 localhost 服务器，提供 OpenAI 兼容 API（127.0.0.1:8080/v1）
- 首次启动向导提供 3 个模型预设并自动下载准备文件
- 通过 JSON 配置调整内存使用与会话长度

## 适用场景

- 在内存不足的 Mac 上本地运行大参数 MoE 模型
- 给 OpenCode 等 OpenAI 兼容客户端提供本地模型端点
- 在不同 Mac 配置上运行并分享基准结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: MoEShift is an SSD-streaming inference engine for Apple Silicon. It loads model experts on demand, leaving more memo
> L81: In OpenCode or another OpenAI-compatible client, set the base URL to
> L89: All three wizard presets support SSD streaming. Other supported GGUF models can load directly

## 星数曲线

```mermaid
xychart-beta
    title "davide-troiani/moeshift 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 146 --> 244
    line [154, 155, 160, 166, 174, 176, 179, 181, 182, 183, 185, 186, 193, 200, 204, 218, 219, 221, 222, 224, 226, 235, 236, 236]
```

2026-12-03 154 → 2027-01-02 236（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `89f847622391` · [字段定义](../../DATASET.md)*
