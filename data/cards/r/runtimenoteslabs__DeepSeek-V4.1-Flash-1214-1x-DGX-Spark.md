# runtimenoteslabs/DeepSeek-V4.1-Flash-1214-1x-DGX-Spark

⭐ 8 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/runtimenoteslabs/DeepSeek-V4.1-Flash-1214-1x-DGX-Spark) · [官网](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/) · 组织维护

**在单台 DGX Spark 上运行 510GB DeepSeek 模型的推理引擎与脚本**

提供在单台 NVIDIA DGX Spark（GB10、128GB 内存）上运行 DeepSeek-V4.1-Flash-1214 的推理引擎和部署脚本。机制包括：2-bit 专家权重从 SSD 流式读取、speculative decoding、专家路由优化，据其基准在单请求下达到 37.3 tok/s。对外提供 OpenAI 兼容 API，支持 thinking、工具调用与最长 120,000 token 的 prompt。限制：需要专用 GB10 硬件、约 360GB 磁盘、约 10 GB/s 的 SSD，API 仅监听 localhost 且无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2-bit 专家权重从 SSD 流式读取，配合 speculative decoding 运行 510GB 模型
- 提供 OpenAI 兼容 API，支持 thinking、工具调用与 120,000 token prompt
- README 给出与 DeepSeek 参考代码的 KL 校验工具（one-box/refcheck/）
- settings.env 提供 CONTEXT、USERS、内存守卫等运行参数

## 适用场景

- 在 GB10 设备上本地部署 DeepSeek 大模型并通过 API 调用
- 本地跑代码编辑类 prompt（README 列出对应实测速度）
- 复现 2-bit 与 4-bit 权重的精度对比基准

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: The engine and scripts to run DeepSeek-V4.1-Flash-1214, a 510 GB model, on a single NVIDIA DGX Spark or another GB10
> L7: - An OpenAI-compatible API with thinking, tool calls and prompts of up to 120,000 tokens.
> L9:  The engine in seven parts with the speed after each step: expert routing 8.4 to 9.5 tok/s, speculative decoding 12.

## 星数曲线

```mermaid
xychart-beta
    title "runtimenoteslabs/DeepSeek-V4.1-Flash-1214-1x-DGX-Spark 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 8, 8]
```

2026-12-21 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `04189db18217` · [字段定义](../../DATASET.md)*
