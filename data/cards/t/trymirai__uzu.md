# trymirai/uzu

⭐ 3,659 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**给开发者的本地模型推理引擎与 CLI/服务端**

uzu 是一个用于运行 AI 模型的 Rust 推理引擎，提供 mirai 命令行工具（浏览、下载、聊天）和 OpenAI 兼容的 HTTP 服务端（/v1/chat/completions，支持流式与图片输入），并为决策类模型提供 System One API。通过 uniffi-rs/pyo3/napi-rs 提供Swift、Python、TypeScript、Kotlin 绑定。运行平台为 Apple Silicon（Metal）、Linux/Windows x86-64（Vulkan，实验性）与 Android；采用自研 Mirai 量化格式，检查点经 lalamo 导出。MIT 许可。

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

- OpenAI 兼容服务端，支持流式、图片输入与决策模型专用 API
- Rust 引擎提供 Swift/Python/TypeScript/Kotlin 多语言绑定
- 自研 Mirai 量化格式，面向解码性能设计
- 支持 Metal、Vulkan（实验性）与 CPU 后端，覆盖桌面与 Android

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话开源模型
- 通过 OpenAI 兼容 API 将本地模型接入现有应用
- 在 Swift/Kotlin/Python/TypeScript 项目中嵌入推理引擎
- 在 Android 设备上部署端侧模型推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L42: <blockquote>
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3340 --> 3688
    line [3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3574, 3607, 3623, 3629, 3632, 3635, 3648, 3652, 3659]
```

2026-11-19 3,369 → 2026-12-18 3,659（+290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `86fa2d2a1ba5` · [字段定义](../../DATASET.md)*
