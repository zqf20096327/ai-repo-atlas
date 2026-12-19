# gpillon/ignis

⭐ 84 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**单卡 RTX 上的 Qwen 系列推理引擎，面向编码 Agent 场景**

用 Rust 与 C++/CUDA 编写的单 GPU 推理引擎，专门服务 Qwen4-35B-A3B、Qwen3.8-27B、Qwen3.8-Flash-Next 与 Qwen-Image-2.1-Turbo，通过 OpenAI 兼容 API 提供流式与非流式补全、图像生成/编辑与 /v1/decide 路由。围绕一个主 Agent 加多个子 Agent 并发访问同一张卡的负载设计：最多八个常驻解码 lane、按字节预算的分页 KV 缓存、会话状态跨请求保留、MTP 投机解码。内置 Playground、Monitor 与 Prometheus 指标。仅支持 RTX 30 系列起的 NVIDIA 卡（12 GB 起），部分模型仅限 Blackwell 32 GB 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个二进制内含 OpenAI 兼容 HTTP API、Playground、Monitor 与 Prometheus 指标
- 无需重启即可在 Qwen 模型间切换，空闲模型五分钟后卸载
- 权重文件按显卡档位自动选择，12 GB 起可运行 Qwen4-35B-A3B
- 支持 1M 上下文、图像输入、MTP/DFlash2 投机解码与零 token 决策

## 适用场景

- 在单张 RTX 卡上本地运行 Qwen 模型供编码 Agent 调用
- 主 Agent 与子 Agent 并发访问同一 GPU 的本地推理服务
- 本地生成与编辑图像（Qwen-Image-2.1-Turbo）
- 通过 OpenAI 兼容端点接入现有客户端

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L56: Ignis is a deliberately specialized engine: **Qwen models, on NVIDIA RTX
> L58: non-streaming completions over the OpenAI v1 API, and is shaped around the
> L139: Rust owns everything above the *step* — scheduling, admission, KV accounting,

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 66 --> 85
    line [67, 70, 71, 72, 74, 75, 76, 79, 80, 81, 82, 83, 84, 84]
```

2026-11-20 67 → 2026-12-19 84（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3968394bcfb6` · [字段定义](../../DATASET.md)*
