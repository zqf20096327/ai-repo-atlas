# davide-troiani/moeshift

⭐ 185 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/davide-troiani/moeshift) · 个人维护

**Mac 用户：让超过内存的 MoE LLM 在 Apple Silicon 上运行**

面向 Apple Silicon 的 SSD 流式 MoE 推理引擎：按需从 SSD 加载专家权重，降低推理时的内存占用，使超过 Mac 内存的模型可运行。首次启动通过向导选择预设模型，下载量化权重后启动本地服务器，每次处理一个推理请求；提供 OpenAI 兼容接口（127.0.0.1:8080/v1），可接入 OpenCode 等客户端。README 给出基于 Qwen4-35B-A3B 量化的延迟、吞吐与峰值内存基准，但未提供可复现的测试细节链接内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按需从 SSD 流式加载 MoE 专家权重，峰值内存 3.43 GB 运行 35B 量化模型
- 本地 OpenAI 兼容服务器（127.0.0.1:8080/v1）
- 首次启动向导提供三个预设模型并自动下载与准备文件
- 基于 llama.cpp / ggml 构建的 brew 安装包

## 适用场景

- 在小内存 Mac 上运行超过物理内存的量化 MoE 模型
- 作为本地 OpenAI 兼容后端接入 OpenCode 等客户端
- 在 24 GB 以下内存的 Mac 上做本地 LLM 推理并分享基准结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: MoEShift is an SSD-streaming inference engine for Apple Silicon. It loads model experts on demand, leaving more memo
> L50: brew install davide-troiani/moeshift/moeshift

## 星数曲线

```mermaid
xychart-beta
    title "davide-troiani/moeshift 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 117 --> 191
    line [123, 126, 127, 128, 129, 131, 138, 144, 148, 151, 152, 154, 155, 160, 166, 174, 176, 179, 181, 182, 183, 185, 185]
```

2026-11-18 123 → 2026-12-17 185（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ba2cb05daf28` · [字段定义](../../DATASET.md)*
