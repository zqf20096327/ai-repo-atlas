# lizhaoliu/modelmap

⭐ 16 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lizhaoliu/modelmap) · [官网](https://modelmap.cc) · 个人维护

**为 Hugging Face 模型生成免权重下载的交互式架构图与部署规划**

粘贴 Hugging Face 模型 id，modelmap 只拉取 config.json，在 PyTorch meta device 上实例化并做 hooked fake forward pass，捕获真实执行顺序与张量形状，生成可缩放的层级架构图；8B 与 671B 模型耗时相同（数秒）。提供 Explore/Flow/Compare/Live 等视图、REST/Python/CLI/MCP 四种 API、服务与微调显存规划（TP/PP、LoRA/QLoRA、ZeRO）、GGUF 等量化检查点读取、本地检查点加载与 PNG/Markdown/CSV/JSON/DOT 导出。面向需要理解模型结构、评估能否部署到指定硬件的开发者；Web UI 构建产物不在仓库内，GitHub 安装不包含 Web UI。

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

- 不下权重：仅读取 config.json，在 meta device 上跑 hooked fake forward pass 推导结构与张量形状
- 服务/微调规划：GPU 显存、TP/PP 切分、KV cache、LoRA/QLoRA、ZeRO-2/3、roofline 速度估算
- 支持 GGUF/FP8/AWQ/GPTQ/bitsandbytes 量化检查点与本地检查点的真实模块树读取
- REST/Python/CLI/MCP 多接口，带 MCP server 供 coding agent 查询模型能否放到指定 GPU

## 适用场景

- 评估某个模型能否放进我的 GPU，或需要什么精度/几张卡
- 浏览并对比模型架构（基座 vs 微调、Qwen2.5 vs Qwen3 的结构差异）
- 给模型卡或博客嵌入架构图/导出 PNG/CSV/README badge
- 在 coding agent 里通过 MCP 查询模型部署显存规划

## 场景标签

 · 领域:模型工具/可视化与部署规划

## 证据(README 行号)

> L7: **No weights are ever downloaded.** modelmap fetches `config.json` (~2 KB), instantiates
> L79:  **MCP server** so a coding agent can ask "will Qwen3-32B fit on 2×A100 at 32k?" — see docs/API.md.
> L81: - **Serving + fine-tuning planner** — *GPUs & fine-tuning* in the map settings has two tabs. *Serve*: GPUs × memory

## 星数曲线

```mermaid
xychart-beta
    title "lizhaoliu/modelmap 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-29"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-11-30 13 → 2026-12-29 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `66bee22d8a5b` · [字段定义](../../DATASET.md)*
