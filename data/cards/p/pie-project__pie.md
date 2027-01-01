# pie-project/pie

⭐ 255 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**给开发者的可编程高性能模型推理服务引擎**

以单一二进制形式发布的推理引擎：在模型旁运行 WebAssembly 程序（inferlet），由应用侧用 Python/JavaScript/Rust 编写解码、采样、缓存与 agent 循环，模型以 Poem 程序描述。支持从 Hugging Face 下载权重并通过 ztensor 导入，含 4 比特量化导入、PEFT LoRA 适配器并行服务与状态保持/fork。对外提供 OpenAI、Anthropic、Gemini 兼容 API。源码构建需 Rust，可选 slangc；官方说明最后发布的版本命令与 main 分支不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- inferlet 以 WebAssembly 形式运行在模型旁，用 Python/JS/Rust 定制解码与采样逻辑
- 单一二进制支持 CUDA、ROCm、Metal、Vulkan、XLA、WebGPU 后端
- pie-server 直接提供 OpenAI、Anthropic、Gemini 兼容 API
- 支持 PEFT LoRA 适配器并行服务与 inferlet 状态的保持与 fork

## 适用场景

- 为 LLM 应用搭建可编程的推理服务后端
- 按应用定制解码、采样与缓存逻辑
- 在同一服务中挂载多个 LoRA 适配器
- 用 OpenAI 兼容客户端接入自托管模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Pie runs WebAssembly programs (*inferlets*) next to the model.
> L91: `pie-server` also serves the OpenAI, Anthropic and Gemini APIs through the

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 245 --> 256
    line [246, 247, 249, 250, 251, 252, 253, 254, 255]
```

2026-12-02 246 → 2027-01-01 255（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4305004795ee` · [字段定义](../../DATASET.md)*
