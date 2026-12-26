# jpezzulli/pennyroyal

⭐ 230 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**单卡 Blackwell GPU 上运行 Qwen3.8 长上下文推理的 SGLang 运行时**

面向单张 NVIDIA RTX PRO 6000 Blackwell 96 GB（SM120）的 SGLang 衍生推理运行时，运行 Qwen3.8 Flash-Next ModelOpt NVFP4 检查点，单请求最高 524,288 token 上下文。嵌入 Rust HTTP 服务器提供 Chat Completions、Responses 与 Anthropic Messages 接口；HiCache（系统 RAM）与 NIXL（NVMe）两级缓存可在服务重启后恢复会话状态。提供预构建容器与源码原生两种安装路径；作者自述为 development preview，仅支持按原始分片布局发布的检查点，不支持用户重打包检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单卡最高 524,288 token 上下文，经 NIXL 持久化缓存可在重启后恢复会话
- 嵌入 Rust 服务器复用 token ID 与缓存模型状态，处理 agent 工具调用回传的历史
- 支持 PNG/JPEG 图片输入（内联或 HTTP URL），Rust 在 CPU 侧处理图片
- Prometheus 指标与可选 Grafana Live 仪表盘监控

## 适用场景

- 在自己拥有的单卡工作站上跑长对话与编码 agent
- 为需要频繁工具调用的 agent 工作流提供本地模型服务
- 服务重启后无需重处理整段长对话的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal ru
> L19: - **Rust serving and cache management.** Chat Completions, Responses and Anthropic Messages now run through an embe
> L59: Penny Royal 3.3 supports **Qwen3.8 Flash-Next checkpoints in NVIDIA’s ModelOpt NVFP4 format** and uses the model’s 

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 220 --> 232
    line [221, 226, 230, 231, 230, 230]
```

2026-12-20 221 → 2026-12-26 230（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8c3503c03c37` · [字段定义](../../DATASET.md)*
