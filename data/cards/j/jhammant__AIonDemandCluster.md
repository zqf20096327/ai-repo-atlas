# jhammant/AIonDemandCluster

⭐ 42 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jhammant/AIonDemandCluster) · 个人维护

**给 Claude Code 用户在租用 GPU 上一键部署开源 LLM**

命令行/TUI 工具：输入 HuggingFace 模型链接，自动估算 VRAM 与量化方案（bf16/fp8/int4），在 vast.ai 搜索并租用最低价 GPU，启动 vLLM 或 llama.cpp 服务，并写入 Claude Code Router 配置使 Claude Code 直接调用自托管模型。提供成本估算、基准测试（TTFT/吞吐/$/1M tokens）、空闲自动销毁、硬性花费上限、按需启停代理和命名 profile 预设。需 vast.ai 账号与 API key，Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成 VRAM 估算→租 GPU→起服务→写 CCR 配置
- 自动按模型格式选择引擎：safetensors→vLLM，GGUF→llama.cpp
- 结构性成本安全：--max-cost 硬上限、TTL、空闲与退出时保证销毁实例
- 本地代理按需启停实例并流式播报预热进度

## 适用场景

- 在 Claude Code 中使用自选开源模型替代默认后端
- 按时计费临时租 GPU 对模型做基准与调参测试
- 设定价格上限和空闲超时后自动启停推理实例

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Spin up any HuggingFace model on a **vast.ai** GPU, serve it with **vLLM**, and drive
> L6: Give it a HuggingFace link; `aiod` figures out how much VRAM the model needs, finds
> L19: vLLM serves the **OpenAI** API. CCR runs locally and translates between them, so the

## 星数曲线

```mermaid
xychart-beta
    title "jhammant/AIonDemandCluster 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-26 42 → 2026-12-31 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `23c990117a0e` · [字段定义](../../DATASET.md)*
