# trymirai/uzu

⭐ 3,607 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**面向 AI 模型的本地推理引擎（Rust，Metal/Vulkan）**

以 Rust 编写的模型推理引擎，通过命令行工具 `mirai` 浏览、下载模型并进行对话，可启动 OpenAI 兼容的 HTTP 服务器（chat/completions 端点，支持流式、图像输入），并为决策类模型提供 System One API。提供 Rust、Python、Swift、TypeScript、Kotlin 五种语言的 SDK 绑定。基于自研 Mirai 量化格式，运行于 Apple Silicon 的 Metal 后端、Linux/Windows 的 Vulkan 后端（标注为实验性）及 CPU，另支持 Android（arm64、Vulkan 1.3）。MIT 许可。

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

- OpenAI 兼容 HTTP 服务器（流式、图像输入、决策模型 API）
- Rust/Python/Swift/TypeScript/Kotlin 五语言 SDK 绑定
- 自研 Mirai 量化格式，检查点经 lalamo 导出为 uzu 格式
- 支持 Metal、Vulkan（实验性）、CPU 后端与 Android 运行

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话开源模型
- 通过 OpenAI 兼容接口将本地模型接入应用
- 在 iOS/Android 应用中嵌入本地推理能力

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
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3242 --> 3640
    line [3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3607]
```

2026-11-12 3,275 → 2026-12-11 3,607（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `934a077445cc` · [字段定义](../../DATASET.md)*
