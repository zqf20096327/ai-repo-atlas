# midagedev/bloomery

⭐ 82 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**为超显存容量的 MoE 模型提供 GPU+CPU 混合推理的服务器**

用 Rust 编写的 LLM 推理服务器，面向大于单卡显存的 MoE 模型：路由专家驻留显存与主机内存，运行时把高频专家迁到卡上，内存不足时从 NVMe 分页。兼容 llama-server 的 HTTP API（OpenAI 与 Anthropic）、GGUF 文件与放置类 flag，客户端无需改动；也支持 NVFP4/FP4-Local 检查点直读、IQ1_S/IQ2_XXS 量化器、跨请求存活的 prompt cache、推测解码。面向需要在 NVIDIA 卡、DGX Spark 或 Apple Silicon 上本地部署大 MoE 模型的开发者，另带面向 coding agent 的 JSON 交互接口与桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU+CPU+NVMe 三层专家放置，可服务权重超主机内存的 MoE 模型
- drop-in 兼容 llama-server：HTTP API（OpenAI/Anthropic）、GGUF、-dev/-ts/-ngl/--cpu-moe 等 flag
- bloomery-quantize 按 llama-quantize 字节一致规则写 IQ1_S/IQ2_XXS 专家量化
- 面向 agent 的 JSON stdout 与命名退出码接口（--recommend/--dry-run）

## 适用场景

- 在本地卡上部署超过显存容量的 Qwen/GLM/DeepSeek 等 MoE 模型
- 为 Claude Code/Codex 等编程 agent 提供本地模型后端
- 用同一套 llama-server 客户端代码切换到本引擎
- 在 Apple Silicon Mac 上以 Metal 后端运行 Qwen MoE GGUF

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  bloomery is a fast LLM inference server for mixture-of-experts models that are larger than the GPU.
> L5:  A drop-in llama-server, in Rust from the HTTP server down to the CUDA kernels.
> L59: - **llama-server compatible.** The same HTTP API (OpenAI and Anthropic), GGUF files and flag spellings, including t

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-06"]
    y-axis "stars" 51 --> 84
    line [53, 61, 63, 64, 68, 73, 76, 77, 78, 77, 78, 80, 82, 82]
```

2026-11-06 53 → 2026-12-06 82（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2b9445e52cee` · [字段定义](../../DATASET.md)*
