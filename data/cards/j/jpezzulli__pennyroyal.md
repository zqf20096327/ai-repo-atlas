# jpezzulli/pennyroyal

⭐ 230 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**单卡 RTX PRO 6000 运行 Qwen3.8 Flash-Next 的 SGLang 推理运行时**

基于 SGLang 的推理运行时，在单张 RTX PRO 6000 Blackwell 96GB 上以 NVFP4 格式运行 Qwen3.8 Flash-Next，支持最高 524,288 token 上下文、FR-Spec 投机解码、HiCache/NIXL 分层会话缓存（GPU/内存/NVMe），单卡可承载七个并发请求。内嵌 Rust HTTP 服务器提供 Chat Completions、Responses 与 Anthropic Messages 接口，并输出 Prometheus 指标。提供预构建容器与源码构建两种安装方式，仅支持按原始分片布局分发的 ModelOpt NVFP4 检查点。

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

- 单卡最高 524,288 token 上下文，HiCache/NIXL 支持重启后从缓存恢复会话
- FR-Spec 投机解码与 Blackwell 优化内核，单卡七个并发请求
- 内嵌 Rust 服务器提供 Chat Completions/Responses/Anthropic Messages 接口与 Prometheus 指标
- 仅支持原生分片布局的 ModelOpt NVFP4 检查点，唯一启动配置为 next

## 适用场景

- 在一张 96GB 显卡上本地运行长对话与编码 agent 工作流
- 部署支持长上下文与工具调用的本地 LLM 服务
- 需要服务器重启后会话状态可恢复的推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal ru
> L13: - **Rust serving and cache management.** Chat Completions, Responses and Anthropic Messages now run through an embe
> L50: |Native|Build the runtime and get the weights, then launch Flash-Next with FR-Spec.|

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 220 --> 231
    line [221, 226, 230]
```

2026-12-20 221 → 2026-12-22 230（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d07a9da4daf6` · [字段定义](../../DATASET.md)*
