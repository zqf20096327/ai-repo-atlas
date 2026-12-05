# trymirai/uzu

⭐ 3,482 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**给开发者的本地 LLM 推理引擎，跑在 Apple Silicon 等 GPU 上**

Rust 编写的模型推理引擎，提供 mirai 命令行工具与桌面应用，用于浏览、下载模型并对话；内置 OpenAI 兼容的 HTTP 服务器（chat/completions、models 端点）与 TypeSafe System One 决策模型 API（choice/noul/score 问题类型），支持图片输入与流式输出。提供 Rust、Python、Swift、TypeScript、Kotlin（含 Android）五种语言的 SDK 绑定。后端支持 Metal、Vulkan（实验性）与 CPU。安装需 Apple Silicon Mac 及 macOS 27 以上；Vulkan 后端依赖 Vulkan SDK、libclang 等组件。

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

- OpenAI 兼容 HTTP 服务器，支持流式输出与图片输入
- Rust/Python/Swift/TypeScript/Kotlin 五语言 SDK 绑定
- Metal、Vulkan（实验性）与 CPU 三种后端
- 决策模型专用 API（choice/noul/score 类型化问答）

## 适用场景

- 在 Apple Silicon Mac 本地运行并对话大模型
- 通过 OpenAI 兼容 API 把本地模型接入应用
- 在 Android 应用中嵌入端侧推理引擎

## 场景标签

 · 领域:LLM 基础设施/推理引擎

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L46: `mirai server` runs an OpenAI-compatible HTTP server:
> L244: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2473 --> 3573
    line [3162, 2564, 3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482]
```

2026-11-02 3,162 → 2026-12-05 3,482（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b0216235c6b6` · [字段定义](../../DATASET.md)*
