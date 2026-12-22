# pie-project/pie

⭐ 251 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**给开发者的可编程高性能模型推理引擎**

Pie 将 WebAssembly 程序（inferlet）运行在模型旁：inferlet 驱动前向计算并持有自身状态，解码、采样、缓存与 agent 循环可用 Python、JavaScript 或 Rust 按应用编写；模型以 Poem 程序描述。产品以单一二进制发行，支持 CUDA、ROCm、Metal、Vulkan、XLA、WebGPU 后端，并通过 driver 提供 OpenAI、Anthropic、Gemini 兼容 API。提供 curl/PowerShell 安装脚本与 cargo 源码构建路径，附带 pie-client/pie-server 客户端库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- inferlet 以 Python/JavaScript/Rust 按应用编写解码、采样、缓存与 agent 循环
- 单一二进制支持 CUDA、ROCm、Metal、Vulkan、XLA、WebGPU 后端
- 通过 driver 提供 OpenAI、Anthropic、Gemini 兼容 API
- 客户端可在多次运行间持有并 fork inferlet 状态

## 适用场景

- 按应用定制解码与采样逻辑的 LLM 推理服务
- 用兼容 API 接入现有 LLM 客户端生态
- 需要跨多 GPU/图形后端部署模型的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Pie runs WebAssembly programs (*inferlets*) next to the model.
> L53: `pie-server` also serves the OpenAI, Anthropic and Gemini APIs through a

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 244 --> 252
    line [245, 246, 247, 249, 250, 251, 251]
```

2026-11-23 245 → 2026-12-22 251（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bc9d0af34882` · [字段定义](../../DATASET.md)*
