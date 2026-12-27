# trymirai/uzu

⭐ 3,702 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**面向 AI 模型的高性能推理引擎，覆盖多平台与多语言**

uzu 是一个用 Rust 编写的推理引擎，提供 CLI（随 Mirai 应用通过 Homebrew 安装）、OpenAI 兼容的 HTTP 服务器，以及 Rust/Python/Swift/TypeScript/Kotlin 五种语言的 SDK 绑定。服务器暴露 chat completions 端点，支持流式输出与图像输入，并为决策模型提供 System One API。运行于 Apple Silicon（Metal）、Linux/Windows（Vulkan，实验性）、CPU 与 Android；自带 Mirai 量化格式，模型检查点托管在 Hugging Face。许可证为 MIT。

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

- OpenAI 兼容 HTTP 服务器，支持流式输出与 base64 图像输入
- Rust/Python/Swift/TypeScript/Kotlin 五语言 SDK 绑定（uniffi-rs/pyo3/napi-rs）
- 自研 Mirai 量化格式，检查点发布在 Hugging Face collections
- 跨平台后端：Metal、Vulkan（实验性）、CPU、Android

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话开源模型
- 通过 OpenAI 兼容端点把本地模型接入应用
- 在 Android 设备上以 Kotlin SDK 集成端侧推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3352 --> 3733
    line [3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3623, 3629, 3632, 3635, 3648, 3652, 3659, 3661, 3663, 3671, 3691, 3697, 3700, 3702, 3702]
```

2026-11-28 3,383 → 2026-12-27 3,702（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38b19b5d295f` · [字段定义](../../DATASET.md)*
