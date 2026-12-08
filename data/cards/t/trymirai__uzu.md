# trymirai/uzu

⭐ 3,553 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**本地 LLM 推理引擎：在苹果芯片等设备上运行模型推理**

以 Rust 编写的模型推理引擎，提供 CLI（随 Mirai 应用经 Homebrew 分发）、OpenAI 兼容 HTTP 服务器及 Rust/Python/Swift/TypeScript/Kotlin 多语言 SDK，覆盖从模型下载到推理配置的流程。自研 Mirai 量化格式，面向解码速度优化。支持 Metal、Vulkan（实验性）与 CPU 后端，可运行于 Apple Silicon、Linux、Windows 及 Android。服务器除 chat completions 外还为 decision 模型提供 System One API。限制：Vulkan 后端尚未达到 Metal 后端的质量与稳定性。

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
- Rust/Python/Swift/TypeScript/Kotlin 五种语言绑定
- 自研 Mirai 量化格式，针对硬件解码性能设计
- Metal、Vulkan（实验性）与 CPU 三种后端

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话开源模型
- 通过 OpenAI 兼容接口为应用提供本地推理服务
- 在移动端（Android arm64）集成设备端推理
- 用 Rust/Python 等语言 SDK 嵌入推理能力到自有应用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A high-performance inference engine for AI models.
> L242: `uzu` is a Rust crate with bindings for Swift and Kotlin (uniffi-rs), Python (pyo3) and TypeScript (napi-rs). It r
> L44: `mirai server` runs an OpenAI-compatible HTTP server:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3209 --> 3584
    line [3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472, 3482, 3498, 3553, 3553]
```

2026-11-08 3,240 → 2026-12-08 3,553（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6bbbce8f7a2c` · [字段定义](../../DATASET.md)*
