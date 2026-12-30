# trymirai/uzu

⭐ 3,706 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**Rust 编写的 LLM 推理引擎，提供 CLI/服务器与多语言 SDK**

以 Rust crate 为核心的推理引擎，提供 CLI 工具（随 Mirai app 经 Homebrew 安装）、OpenAI 兼容的 HTTP 服务器（chat/completions 与决策模型 System One API），以及 Swift、Kotlin、Python、TypeScript、Rust 五种语言的 SDK 绑定。自带 Mirai 量化格式，检查点经 lalamo 导出为 uzu 格式并发布在 Hugging Face。后端支持 Metal、Vulkan（实验性）与 CPU，覆盖 Apple Silicon、Linux、Windows 与 Android。限制：README 以 Apple 平台基准为主，Vulkan 后端被标注未达 Metal 的质量与稳定性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 HTTP 服务器，支持流式输出与图像输入
- 决策模型 TypeSafe System One API（choice/noul/score 问题类型）
- Rust/Swift/Kotlin/Python/TypeScript 五语言 SDK
- Mirai 量化格式检查点，运行于 Metal/Vulkan/CPU

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话 LLM
- 为应用接入本地推理服务器（OpenAI 兼容端点）
- 在 Android/桌面端通过 Kotlin/Swift SDK 集成推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L44: `mirai server` runs an OpenAI-compatible HTTP server:
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3363 --> 3737
    line [3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3623, 3629, 3632, 3635, 3648, 3652, 3659, 3661, 3663, 3671, 3691, 3697, 3700, 3702, 3703, 3706]
```

2026-12-01 3,394 → 2026-12-30 3,706（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `78558ec8dca8` · [字段定义](../../DATASET.md)*
