# youssofal/MTPLX

⭐ 3,029 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/youssofal/MTPLX) · [官网](https://mtplx.com) · 个人维护

**在 Apple Silicon Mac 上本地运行 Qwen 等 LLM 的推理引擎**

MTPLX 提供 macOS 原生应用与 CLI，以自研 C++/Metal 引擎在 M1–M5 Apple Silicon 上运行 Qwen 4 35B-A3B、Qwen 3.8 Flash Next 125B、Inkling 2 Mini 等模型。默认无损执行（全精度 KV cache、DFlash2 块草稿、经拒绝采样验证的 MTP 投机解码），S-Mode 为默认关闭的可选开关。内置 `mtplx serve` 兼容 OpenAI/Anthropic API，供 Claude Code、Cursor 等客户端接入；应用按内存自动推荐模型档位。仅支持 macOS 14+ 的 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 C++/Metal 引擎覆盖 M1 至 M5 Ultra，去 Python 化的解码/草稿/验证循环
- 无损 MTP 投机解码：拒绝采样+残差校正，无第二草稿模型
- S-Mode 为单开关选项（默认关闭），INT8 prefill/KV cache 换速度
- 内置 Anthropic/OpenAI 兼容本地服务端，支持 Claude Code/Codex/Cursor 等客户端

## 适用场景

- 在 M 系列芯片 Mac 上本地跑大模型写代码
- 把本地模型接入 Claude Code/OpenCode/Cursor 等编码客户端
- 按统一内存大小（16–256GB）选择适配的模型量化包

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: MTPLX is the project that brought native multi-token prediction (MTP) to the Mac, rebuilt in custom C++ and Metal f
> L111: Then point OpenCode, Pi, Hermes, Claude Code, Cline, Cursor or anything that speaks the OpenAI or Anthropic API at
> L66: brew install youssofal/mtplx/mtplx

## 星数曲线

```mermaid
xychart-beta
    title "youssofal/MTPLX 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2684 --> 3059
    line [2715, 2720, 2723, 2726, 2727, 2731, 2768, 2801, 2829, 2842, 2855, 2860, 2864, 2872, 2882, 2893, 2914, 2960, 2970, 2981, 2998, 3010, 3019, 3022, 3025, 3028]
```

2026-11-17 2,715 → 2026-12-16 3,028（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `bf04bdb77339` · [字段定义](../../DATASET.md)*
