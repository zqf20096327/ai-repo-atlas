# Yunado/dsh-qwen-local-qol

⭐ 31 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Yunado/dsh-qwen-local-qol) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供本地 Qwen3.8 运行的 QoL 插件**

面向 DeepSeek Harness（DSH）的插件，用于在本地运行 Qwen3.8 系列模型（27B/Flash-Next），无需修改核心或补丁文件。机制上支持四条本地推理引擎线路（llama.cpp/NInfer/TabbyAPI/oMLX），逐请求发送 thinking 预算（reasoning_effort + reasoning_budget_tokens），提供压缩后端：裁剪 summarizer 预填、按窗口推导输出帽并运行 thinking-off，避免输出配额被 thinking 消耗；另带流完整性检查（无 finish_reason 即判 PROVIDER_PROTOCOL_ERROR）与实时设置 tab。通过 dsh plugin 命令安装，与特定 DSH 主机版本存在版本对应关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐请求 thinking 预算，按引擎线路以不同字段发送
- 压缩后端裁剪预填并按窗口推导输出帽，thinking-off 运行
- 工具结果中的图像块随请求传输，不可读时降级为文本占位
- 设置 tab 实时配置各线路，配置热更新持久化

## 适用场景

- 本地跑 Qwen3.8 时控制每次请求的思考 token 预算
- 长会话接近上下文窗口时自动压缩历史
- 防止流式连接中途断开时把截断输出当作完整回答

## 场景标签

 · 领域:LLM 本地推理工具链

## 证据(README 行号)

> L9: A QoL plugin for DeepSeek Harness (DSH) for running **Qwen3.8 locally**, with no core patches and no pi-ai patchfile
> L12: - **Serving engines**: llama.cpp `llama-server` · NInfer · TabbyAPI (ExLlamaV3) · oMLX (Apple Silicon MLX)
> L18: dsh plugin --profile web add github:Yunado/dsh-qwen-local-qol#v0.3.10

## 星数曲线

```mermaid
xychart-beta
    title "Yunado/dsh-qwen-local-qol 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-12-07 29 → 2026-12-11 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `be662cc7f294` · [字段定义](../../DATASET.md)*
