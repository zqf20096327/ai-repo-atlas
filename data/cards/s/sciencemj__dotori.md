# sciencemj/dotori

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sciencemj/dotori) · [官网](https://huggingface.co/sciencemj/Qwen4-35B-A3B-4bit-on-ssd) · 个人维护

**在 Apple Silicon Mac 上以约 7.2 GB 内存本地运行大模型**

一个基于 MLX 的本地推理引擎，通过把 MoE 模型的专家权重留在 SSD、仅保留最近使用的专家在内存中（Disk-Offloaded Transformer, On-demand Routed Inference），使 4 bit 量化下 31 GB 的 Qwen4-35B-A3B 能在 16 GB 内存的 Mac 上以约 7.2 GB 内存、每秒 40–50 token 运行。提供终端对话界面（含思考过程展示、专家加载可视化）、图片理解可选扩展、Python API、兼容 OpenAI chat API 的本地服务器，以及启动编码 agent pi 的命令。仅支持 Apple Silicon Mac，速度依赖 SSD 与内存带宽，官方仅在 M5 机型上测得数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重留 SSD、按需读入内存的 MoE 卸载推理机制
- 兼容 OpenAI chat API 的本地服务器，支持 stream/tools/reasoning_effort
- 终端对话界面含专家加载可视化与可关闭的像素松鼠动画
- 可选图片理解扩展（JPEG/PNG/WebP/HEIC/GIF）

## 适用场景

- 在 16 GB 内存的 Mac 上本地运行 35B 级 MoE 模型问答
- 为使用 OpenAI SDK 的本地程序提供推理服务
- 配合 pi 编码 agent 在终端读写代码
- 对收据等图片提问做本地多模态问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: *Dotori* (도토리) is Korean for acorn. A squirrel buries its acorns and digs up only the ones it needs; this engine do
> L12: that with the experts of a large model. **D**isk-**O**ffloaded **T**ransformer, **O**n-demand **R**outed **I**nfere
> L110: `dotori serve` answers at `http://127.0.0.1:8435/v1` like OpenAI's chat API, so most programs that use OpenAI only

## 星数曲线

```mermaid
xychart-beta
    title "sciencemj/dotori 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b901ce6488b` · [字段定义](../../DATASET.md)*
