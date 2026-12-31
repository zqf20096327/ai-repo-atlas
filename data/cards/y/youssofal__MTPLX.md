# youssofal/MTPLX

⭐ 3,075 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/youssofal/MTPLX) · [官网](https://mtplx.com) · 个人维护

**在 Apple Silicon Mac 上运行大模型的本地推理引擎与应用**

MTPLX 提供 Mac 应用与命令行工具，用多 token 预测（MTP）加速 Qwen、Mistral、Inkling 等模型在 M1–M5 芯片上的本地推理，默认不做 KV 缓存压缩、推理结果经完整模型校验，并可切换 S-Mode 降低精度换取速度。面向希望在 Mac 本地运行模型并接入编码 agent 的用户，通过 OpenAI 与 Anthropic 兼容 API 对外服务。需要 Apple Silicon 与 macOS 14 及以上，大内存模型包对内存要求高。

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

- Mac 应用与 CLI 双形态，提供 OpenAI 与 Anthropic 兼容 API
- 多 token 预测加速，默认无损（不压缩 KV 缓存/注意力/激活），每个推测 token 经完整模型校验
- 按内存分三档模型包（Bare Speed / Optimized Speed / Optimized Quality），M1/M2 另有 FP16 构建
- 一键启动 Claude Code、Codex、OpenCode 等编码 agent，多 agent 可共享同一实例

## 适用场景

- 在 Mac 本地离线运行大模型做对话、看图与写代码
- 把本地模型接入 Claude Code / Codex / OpenCode 等编码 agent
- 按 Mac 内存选择合适的模型精度档位
- 为本地模型建立 OpenAI/Anthropic 兼容的 API 端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **MTPLX runs large language models on your own Mac, quickly and without giving up quality.** It is a free, open-sou
> L37: Claude Code, Codex, OpenCode, Pi and Hermes start from the app with one click. Anything else that speaks the OpenAI
> L104: How MTPLX compares with other Apple Silicon local inference engines, with a version, a machine and a date on every

## 星数曲线

```mermaid
xychart-beta
    title "youssofal/MTPLX 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2843 --> 3096
    line [2864, 2872, 2882, 2893, 2914, 2960, 2970, 2981, 2998, 3010, 3019, 3022, 3025, 3028, 3029, 3035, 3041, 3044, 3049, 3054, 3056, 3057, 3060, 3063, 3067, 3072, 3075]
```

2026-12-01 2,864 → 2026-12-31 3,075（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `578dd6ecdd65` · [字段定义](../../DATASET.md)*
