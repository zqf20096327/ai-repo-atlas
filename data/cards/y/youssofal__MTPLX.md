# youssofal/MTPLX

⭐ 3,010 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/youssofal/MTPLX) · [官网](https://mtplx.com) · 个人维护

**Apple Silicon 本地 LLM 推理引擎与 Mac 应用，提供 MTP 加速**

MTPLX 是面向 Apple Silicon Mac 的本地推理引擎，以原生应用与 CLI 分发，内置 C++/Metal 推理路径，支持 Qwen 4 35B-A3B、Flash Next 125B、Inkling 2 Mini 等模型的下载与运行。机制上默认无损输出（全精度 KV cache、经拒绝采样校验的投机解码），提供默认关闭的 S-Mode 提速开关；应用自动检测内存并推荐模型档位，通过 OpenAI/Anthropic 兼容 API 在本地端口供客户端接入。限制：仅支持 Apple Silicon（M1+）与 macOS 14+，不同模型档位有最低内存要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/Metal 引擎支持 M1 至 M5 Ultra 的 Apple Silicon Mac
- 默认无损推理：全精度 KV cache + 经拒绝采样验证的 MTP 投机解码
- Mac 应用自动检测硬件、按内存推荐并下载模型，CLI 提供 serve/pull/start 命令
- 本地 OpenAI/Anthropic 兼容 API 端点，可接入 OpenCode、Claude Code、Cursor 等客户端

## 适用场景

- 在 Mac 上本地运行 Qwen/Inkling 等模型做编码与视觉任务
- 为 Claude Code、Cursor 等编程客户端提供本地推理后端
- 按自身 Mac 内存选择合适的模型精度档位

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: MTPLX is the project that brought native multi-token prediction (MTP) to the Mac, rebuilt in custom C++ and Metal f
> L111: Then point OpenCode, Pi, Hermes, Claude Code, Cline, Cursor or anything that speaks the OpenAI or Anthropic API at
> L72: Requirements: Apple Silicon (M1 or newer), macOS 14+. The app and CLI use

## 星数曲线

```mermaid
xychart-beta
    title "youssofal/MTPLX 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2673 --> 3040
    line [2703, 2706, 2709, 2715, 2720, 2723, 2726, 2727, 2731, 2768, 2801, 2829, 2842, 2855, 2860, 2864, 2872, 2882, 2893, 2914, 2960, 2970, 2981, 2998, 3010]
```

2026-11-13 2,703 → 2026-12-12 3,010（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7b36cfb36dbe` · [字段定义](../../DATASET.md)*
