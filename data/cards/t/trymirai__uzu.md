# trymirai/uzu

⭐ 3,716 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**给开发者在 Apple Silicon 等设备本地运行 AI 模型的推理引擎**

uzu 是用 Rust 编写的模型推理引擎，支持 Metal、Vulkan（实验性）与 CPU 后端，运行于 macOS（Apple Silicon）、Linux、Windows 与 Android。随附 mirai CLI 与桌面应用，用于浏览、下载模型并对话；`mirai server` 提供 OpenAI 兼容的 HTTP 服务，含流式 chat completions、图像输入与决策模型 TypeSafe System One API。提供 Rust、Python、Swift、TypeScript、Kotlin 多语言 SDK，并使用自研 Mirai 量化格式（checkpoint 经 lalamo 导出为 uzu 格式）。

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
- Rust/Python/Swift/TypeScript/Kotlin 五种语言绑定
- 自研 Mirai 量化格式，面向解码性能优化

## 适用场景

- 在 Apple Silicon Mac 上本地运行大语言模型并对话
- 为应用集成 OpenAI 兼容的本地推理服务
- 通过多语言 SDK 在桌面或 Android 应用内嵌入推理能力

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r
> L44: `mirai server` runs an OpenAI-compatible HTTP server:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3448 --> 3738
    line [3472, 3482, 3498, 3553, 3574, 3607, 3623, 3629, 3632, 3635, 3648, 3652, 3659, 3661, 3663, 3671, 3691, 3697, 3700, 3702, 3703, 3706, 3714, 3714]
```

2026-12-04 3,472 → 2027-01-02 3,714（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e8ebae3f0a55` · [字段定义](../../DATASET.md)*
