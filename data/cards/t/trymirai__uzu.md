# trymirai/uzu

⭐ 3,394 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**面向应用开发者的本地模型推理引擎，支持 Rust/Python/Swift/TS 绑定**

以 Rust 实现的模型推理引擎，通过 uniffi-rs/pyo3/napi-rs 提供 Swift、Python、TypeScript 绑定，用于在应用内直接部署模型推理。提供高层 API、统一模型配置、结构化输出（JSON schema 约束）、工具调用与会话复用；后端支持 Metal、Vulkan（实验性）与 CPU，并利用 Apple 统一内存。模型下载与推理配置自动处理，使用自有模型格式（可用 lalamo 转换导出）。附带 CLI 交互界面与 OpenAI 兼容的 HTTP 服务器模式（/v1/chat/completions）及决策模型 API。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种语言绑定：Rust 原生 + Swift/Python/TypeScript
- 后端支持 Metal、Vulkan（实验性）、CPU，利用 Apple 统一内存
- 结构化输出（Grammar/JSON schema）、工具调用、会话共享实例
- OpenAI 兼容 HTTP 服务器与决策模型 System One API

## 适用场景

- 在 iOS/macOS 应用内嵌本地模型推理
- 用自有模型格式导出并在本地运行开源模型
- 通过 OpenAI 兼容接口向本地应用提供 chat completions 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A high-performance inference engine for AI models. It allows you to deploy AI directly in your app with **zero laten
> L298: `uzu` is a native Rust crate with bindings available for:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2481 --> 3477
    line [2797, 2983, 3035, 3093, 3133, 3162, 2564, 3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394]
```

2026-10-28 2,797 → 2026-11-30 3,394（+597）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9b4786df6abe` · [字段定义](../../DATASET.md)*
