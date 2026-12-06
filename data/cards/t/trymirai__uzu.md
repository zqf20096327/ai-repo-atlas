# trymirai/uzu

⭐ 3,498 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**Apple Silicon 上的高性能 AI 模型推理引擎**

以 Rust 编写的推理引擎，提供 Homebrew 安装的 mirai 桌面应用与 CLI：浏览、下载模型并进行聊天推理；内置 OpenAI 兼容 HTTP 服务器，支持流式 chat completions 与图像输入，并为决策模型提供 TypeSafe System One API（choice/noul/score 问题类型）。提供 Rust、Python、Swift、TypeScript、Kotlin（含 Android）五种语言 SDK，底层支持 Metal、Vulkan（实验性）与 CPU 后端，配套自研 Mirai 量化格式。macOS 需 Apple Silicon；Vulkan 后端尚未达到 Metal 后端的成熟度。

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

- OpenAI 兼容 HTTP 服务器（流式/图像输入），并提供决策模型专用 API
- Rust/Python/Swift/TypeScript/Kotlin 五种语言 SDK
- 自研 Mirai 量化格式，checkpoint 通过 lalamo 导出为 uzu 格式
- 支持 Metal、Vulkan（实验性）与 CPU 后端，可运行于 Android（arm64 + Vulkan 1.3）

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话大模型
- 通过 OpenAI 兼容 API 将本地模型接入应用
- 为 Rust/Python/Swift/TS/Kotlin 应用嵌入推理引擎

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
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2471 --> 3591
    line [2564, 3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498]
```

2026-11-06 2,564 → 2026-12-06 3,498（+934）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `08c92d2d9638` · [字段定义](../../DATASET.md)*
