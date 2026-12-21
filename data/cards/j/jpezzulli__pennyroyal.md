# jpezzulli/pennyroyal

⭐ 226 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**在单张 RTX PRO 6000 上运行 Qwen3.8 长上下文推理的服务器**

基于 SGLang 派生代码构建的推理运行时，面向单张 NVIDIA RTX PRO 6000 Blackwell 96 GB（SM120）GPU，运行 Qwen3.8 Flash-Next ModelOpt NVFP4 检查点，支持最高 524,288 token 上下文。关键机制包括 FR-Spec 窄化草案头、HiCache/NIXL 三级缓存（GPU/系统 RAM/NVMe）跨重启恢复会话状态、嵌入 Rust 服务器提供 Chat Completions/Responses/Anthropic Messages 接口与 Prometheus 监控。支持预构建容器或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡支持最多 7 个并发请求与 524K token 上下文
- HiCache 与 NIXL NVMe 缓存使会话状态跨服务器重启恢复
- 嵌入 Rust 服务器提供 OpenAI/Anthropic 兼容接口与 Prometheus 指标
- 支持 NVFP4 检查点与原生 NEXTN 预测头、FR-Spec 投机解码

## 适用场景

- 在单张 Blackwell 工作站 GPU 上本地运行长对话与编码 agent
- 多轮工具调用场景下复用缓存前缀减少重复处理
- 需要 Anthropic Messages 兼容接口的本地推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal ru
> L55: Penny Royal 3.3 supports **Qwen3.8 Flash-Next checkpoints in NVIDIA’s ModelOpt NVFP4 format** and uses the model’s 
> L144: The SGLang-derived source is Apache-2.0. Model checkpoints and third-party

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 220 --> 227
    line [221, 226]
```

2026-12-20 221 → 2026-12-21 226（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `410aae7c447f` · [字段定义](../../DATASET.md)*
