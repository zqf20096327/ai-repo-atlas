# pie-project/pie

⭐ 254 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pie-project/pie) · [官网](https://pie-project.org) · 组织维护

**可编程高性能模型推理服务引擎，WebAssembly inferlet 随模型运行**

通用推理运行时：模型旁运行 WebAssembly 程序（inferlet），由应用以 Python、JavaScript 或 Rust 编写解码、采样、缓存与 agent 循环，并持有自身状态；模型以 Poem 程序描述，单一二进制覆盖多 GPU/图形后端。安装走源码编译或官方脚本，检查点经 ztensor 导入后由 pie-server 提供服务，同时兼容 OpenAI、Anthropic 与 Gemini API；支持 4-bit 权重导入与客户端状态保持/分叉。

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

- inferlet 以 Python/JavaScript/Rust 编写解码、采样、缓存与 agent 循环
- 单一二进制支持 CUDA、ROCm、Metal、Vulkan、XLA、WebGPU
- pie-server 兼容提供 OpenAI、Anthropic、Gemini API
- 支持 4-bit 权重导入与 inferlet 状态跨请求保持及分叉

## 适用场景

- 为 LLM/多模态模型自建推理服务并兼容 OpenAI API 调用
- 以应用定制解码、采样与 agent 循环逻辑的推理部署
- 在多种 GPU 后端上运行同一推理服务二进制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Pie runs WebAssembly programs (*inferlets*) next to the model.
> L10: Rust. Models are Poem programs; Pie ships as one binary for CUDA,
> L80: `pie-server` also serves the OpenAI, Anthropic and Gemini APIs through the

## 星数曲线

```mermaid
xychart-beta
    title "pie-project/pie 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 245 --> 255
    line [246, 247, 249, 250, 251, 252, 253, 254, 254]
```

2026-12-01 246 → 2026-12-31 254（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `26665dd15bd9` · [字段定义](../../DATASET.md)*
