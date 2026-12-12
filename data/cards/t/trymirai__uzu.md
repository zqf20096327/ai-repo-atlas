# trymirai/uzu

⭐ 3,623 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**AI 模型高性能推理引擎，面向 Apple Silicon 等多平台本地部署**

Rust 编写的推理引擎，通过 mirai CLI 与桌面应用提供模型浏览、下载与对话，内置 OpenAI 兼容 HTTP 服务器（/v1/chat/completions、流式输出、图像输入）和面向决策模型的 TypeSafe System One API。提供 Rust、Python、Swift、TypeScript、Kotlin 五种语言 SDK，底层绑定 uniffi-rs/pyo3/napi-rs。模型以自研 Mirai 量化格式分发，Metal 后端为主，Vulkan（实验性）与 CPU 可用，支持 macOS、Linux、Windows 及 Android。Vulkan 后端声明尚未达到 Metal 的质量与稳定性。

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
- Rust/Python/Swift/TypeScript/Kotlin 五语言 SDK
- 自研 Mirai 量化格式，checkpoint 经 lalamo 导出为 uzu 格式
- 跨平台后端：Metal、Vulkan（实验性）与 CPU

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话大模型
- 通过 OpenAI 兼容接口把本地模型接入应用
- 在 Kotlin/Android 应用中嵌入推理引擎
- 用 System One API 做结构化决策问答

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L44: `mirai server` runs an OpenAI-compatible HTTP server:
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3287 --> 3653
    line [3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3623]
```

2026-11-13 3,317 → 2026-12-12 3,623（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f908231b461a` · [字段定义](../../DATASET.md)*
