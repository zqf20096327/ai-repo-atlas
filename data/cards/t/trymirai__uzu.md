# trymirai/uzu

⭐ 3,648 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**面向 AI 模型的本地推理引擎，支持多语言 SDK 与服务端部署**

基于 Rust 的推理引擎，以 Rust crate 为核心，通过 uniffi-rs、pyo3、napi-rs 提供 Swift、Kotlin、Python、TypeScript 绑定。附带 mirai 桌面应用与 CLI，可浏览、下载模型并对话；`mirai server` 提供 OpenAI 兼容的 HTTP 服务，支持流式输出、图像输入，并为决策模型提供 TypeSafe System One API。使用自研 Mirai 量化格式（含 Mirai-M/L/S 档位），checkpoint 存放于 Hugging Face collections。运行平台为 Apple Silicon（Metal）、Linux/Windows（Vulkan，实验性）与 Android（arm64 + Vulkan 1.3）。Vulkan 后端质量与稳定性尚未与 Metal 对齐。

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

- 提供 Rust、Python、Swift、TypeScript、Kotlin 五种语言 SDK 绑定
- OpenAI 兼容 HTTP 服务端，支持流式、图像输入与结构化决策问答 API
- 自研 Mirai 量化格式（M/L/S 档位），为解码性能做了硬件友好取舍
- Metal / Vulkan / CPU 后端，支持 macOS、Linux、Windows 与 Android

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话大语言模型
- 通过 OpenAI 兼容 API 在本地集成模型推理
- 在移动端（Android）应用中嵌入本地推理能力
- 用决策模型对状态文本做结构化判断问答

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r
> L44: `mirai server` runs an OpenAI-compatible HTTP server:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3329 --> 3677
    line [3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3623, 3629, 3632, 3635, 3648]
```

2026-11-17 3,358 → 2026-12-16 3,648（+290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9a022a1b6e94` · [字段定义](../../DATASET.md)*
