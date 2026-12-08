# cutlerbenjamin1-cmd/qwen38-megakernel

⭐ 34 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/cutlerbenjamin1-cmd/qwen38-megakernel) · 个人维护

**单张24GB GPU运行Qwen3.8-27B的CUDA推理引擎与服务器**

为单一模型 Qwen3.8-27B 构建的 CUDA 引擎与服务器，在 RTX 3090 上以 MTP 投机解码（最多7个 draft，可选 deep-pass 达15个）加速生成，README 给出与 llama.cpp llama-server 的对比基准数据。提供 OpenAI、Anthropic 与 OpenAI Responses API 兼容接口，供编码 agent 与聊天 UI 直连；支持跨会话、编辑与恢复的精确对话缓存，并以低比特 KV 预设把 262k 上下文放进 24GB 显存。提供 Windows/Linux 预编译包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MTP 投机解码（最多 7 drafts，可选 deep-pass 构建 15 drafts），README 声明 greedy 输出与 draft 数无关
- OpenAI / Anthropic / Responses API 兼容接口，README 称已用 11 个编码 agent 与聊天 UI 测试
- 低比特 KV 预设（K 5-6 bit，最近 2.5k-3.2k 位置 8 bit）在 24GB 上容纳完整 262k 上下文
- 支持多 agent 并发（--agents 4）与 CPU 上的图像/视频编码

## 适用场景

- 在单张 24GB 消费级显卡上本地运行 Qwen3.8-27B 供编码 agent 调用
- 需要长上下文（最长 262k token）的本地推理服务
- 需要可复现 agent 运行的场景（缓存会话与全新请求输出逐位一致）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: of its weight. It speaks the OpenAI, Anthropic and OpenAI Responses APIs, so coding agents and chat UIs connect to i
> L61: - **OpenAI, Anthropic and Responses APIs**, tested with 11 coding agents and chat UIs.
> L66: - **Prebuilt packages** for Windows and Linux.

## 星数曲线

```mermaid
xychart-beta
    title "cutlerbenjamin1-cmd/qwen38-megakernel 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 16 --> 35
    line [17, 20, 21, 22, 23, 28, 29, 30, 31, 34, 34]
```

2026-11-08 17 → 2026-12-08 34（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f880981cae8d` · [字段定义](../../DATASET.md)*
