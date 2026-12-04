# trymirai/uzu

⭐ 3,472 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**嵌入应用内直接运行 AI 模型的多语言推理引擎**

用 Rust 编写的推理引擎，供开发者把模型部署进自己的应用，在本地完成推理，无需外部推理服务。提供 Rust/Python/Swift/TypeScript/Kotlin 五种语言绑定（uniffi-rs/pyo3/napi-rs），支持 Metal、Vulkan（实验性）和 CPU 三种后端；示例覆盖聊天、云模型调用、共享实例、结构化输出（Grammar/JSON schema）、工具调用与视觉输入。自带 CLI 可下载和交互模型，并可启动 OpenAI 兼容的 HTTP 服务器。使用自有模型格式，可用配套工具 lalamo 自行转换模型。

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

- 五种语言绑定（Rust/Python/Swift/TypeScript/Kotlin）
- Metal/Vulkan/CPU 三种后端，覆盖 Apple silicon、x86-64 与 Android arm64
- 支持结构化输出、工具调用与视觉输入
- 提供 OpenAI 兼容 HTTP 服务器端点 /v1/chat/completions

## 适用场景

- 在移动端或桌面应用内嵌本地模型推理
- 本地起一个 OpenAI 兼容的推理服务
- 需要带 schema 的结构化模型输出
- 给聊天应用加图像问答能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A high-performance inference engine for AI models. It allows you to deploy AI directly in your app with **zero laten
> L448: `uzu` is a native Rust crate with bindings available for:
> L514: You can also run `uzu` as an OpenAI-compatible HTTP server:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2474 --> 3562
    line [3133, 3162, 2564, 3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410, 3472]
```

2026-11-01 3,133 → 2026-12-04 3,472（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a222b29fa494` · [字段定义](../../DATASET.md)*
