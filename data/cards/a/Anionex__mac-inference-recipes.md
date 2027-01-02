# Anionex/mac-inference-recipes

⭐ 55 · Metal · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Anionex/mac-inference-recipes) · 个人维护 · 中文 README

**Apple Silicon 上本地运行 LLM 的配方与实测数据集**

面向 Mac（Apple Silicon）用户的本地推理配方仓库：为每个模型目录提供独立安装说明、运行脚本与测试数据，覆盖 Qwen4-35B-A3B（Hybrid Q4 MLX、Splash 后端）与 MiniCPM-o 5.5（llama.cpp-omni、Metal 后端）两类用例，并给出 M5 Pro 48 GB 上的吞吐与延迟实测口径。仓库由 Anionex/qwen4-mac-recipes 原地更名而来，旧目录环境可沿用；自有代码采用 Apache-2.0，模型与上游引擎许可见各模型目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型目录含独立安装说明、运行脚本和测试数据
- 提供 M5 Pro 48 GB 统一内存下的吞吐/延迟实测数据
- 支持 MLX、Splash、llama.cpp-omni、Metal 多种后端
- 支持本地 API、GGUF、读图、全双工语音等运行方式

## 适用场景

- 在 Apple Silicon Mac 上部署 Qwen4-35B-A3B 并启动本地 API
- 用 llama.cpp-omni 与 Metal 在本机跑 MiniCPM-o 5.5 的语音与摄像头交互
- 参考实测数据与统计口径选择合适的量化与后端方案

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Apple Silicon 本地推理配方与实测。每个模型目录都提供独立的安装说明、运行脚本和测试数据。点模型名开始部署，点实测看数据和测试条件。
> L7: |Qwen4-35B-A3B|文本、读图、本地 API · Hybrid Q4 MLX、Splash 1.8.2、IncoAI DFlash2|单路 Decode 112.5 tok/s|
> L8: |MiniCPM-o 5.5|全双工语音、摄像头、屏幕共享、工具调用 · 官方 Q4_K_M、llama.cpp-omni、Metal|纯文本 Decode 74.44 tok/s，开启工具调用后每秒输入单元的提交延迟 P95 为 

## 星数曲线

```mermaid
xychart-beta
    title "Anionex/mac-inference-recipes 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2027-01-01 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e38ab03a32fe` · [字段定义](../../DATASET.md)*
