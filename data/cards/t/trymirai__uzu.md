# trymirai/uzu

⭐ 3,410 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/trymirai/uzu) · [官网](https://trymirai.com) · 组织维护

**面向应用开发者的本地模型推理引擎，嵌入 App 部署 AI**

Rust 编写的模型推理引擎，提供 Rust/Python/Swift/TypeScript/Kotlin 五种语言绑定，用于在应用内直接部署模型运行。支持 chat、cloud 模型、共享实例、结构化输出（Grammar 指定 JSON schema）、tool calls 与 vision 图像问答等能力；后端为 Metal、Vulkan（实验性）与 CPU，Apple 设备利用统一内存。模型下载与推理配置自动处理，采用自有模型格式（可用 lalamo 导出），亦可作为 OpenAI 兼容 HTTP 服务器运行。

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

- 五种语言绑定：Rust/Swift/Kotlin/Python/TypeScript
- 支持结构化输出、tool calls、vision 与决策模型 TypeSafe API
- 后端：Metal、Vulkan（实验性）、CPU
- 可作 OpenAI 兼容 HTTP 服务器运行

## 适用场景

- 在 iOS/macOS 应用中本地集成模型推理
- 通过 OpenAI 兼容服务器对外提供模型服务
- 为聊天应用添加工具调用与图像理解能力
- 用决策模型对状态文本做选择/是答/评分问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A high-performance inference engine for AI models. It allows you to deploy AI directly in your app with **zero laten
> L431: `uzu` is a native Rust crate with bindings available for:

## 星数曲线

```mermaid
xychart-beta
    title "trymirai/uzu 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2480 --> 3494
    line [3093, 3133, 3162, 2564, 3240, 3253, 3260, 3275, 3317, 3331, 3348, 3358, 3365, 3369, 3372, 3375, 3379, 3382, 3380, 3382, 3383, 3392, 3394, 3398, 3410]
```

2026-10-31 3,093 → 2026-12-03 3,410（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ce4df129b19a` · [字段定义](../../DATASET.md)*
