# pie-project/pie

⭐ 252 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**可编程高性能模型推理服务引擎，应用级定制解码与推理**

Pie 以单个二进制提供模型服务，核心机制是把 WebAssembly 程序（inferlet）运行在模型旁边：inferlet 驱动前向传播并持有状态，解码、采样、缓存与 agent 循环按应用以 Python/JavaScript/Rust 编写；模型以 Poem 程序描述。支持从 Hugging Face 导入 checkpoint 后通过 pie-server 提供服务，并对外暴露 OpenAI、Anthropic、Gemini API。需从源码以 Rust 编译构建，支持 Linux/macOS/WSL/Windows 的安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- inferlet 以 WebAssembly 运行在模型旁，应用级定制解码/采样/缓存/agent 循环
- 单二进制支持 CUDA、ROCm、Metal、Vulkan、XLA、WebGPU
- pie-server 提供 OpenAI、Anthropic、Gemini 兼容 API
- 客户端可在多次运行间持有并 fork inferlet 状态（working set）

## 适用场景

- 为自部署的开源权重模型提供 API 服务
- 编写自定义解码/采样逻辑的推理应用
- 构建需要跨请求持有与分叉模型状态的 agent 应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Pie runs WebAssembly programs (*inferlets*) next to the model.
> L10: Rust. Models are Poem programs; Pie ships as one binary for CUDA,
> L77: `pie-server` also serves the OpenAI, Anthropic and Gemini APIs through the

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 244 --> 253
    line [245, 246, 247, 249, 250, 251, 252]
```

2026-11-25 245 → 2026-12-24 252（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `639737148340` · [字段定义](../../DATASET.md)*
