# intel/gpu-ai-skills

⭐ 54 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/intel/gpu-ai-skills) · 组织维护

**在 Intel GPU 上运行/基准/剖析 HF 模型的 Agent 技能集**

Intel 维护的一组 Agent Skills，遵循 Agent Skills 规范，面向 Intel Arc/Battlemage（XPU）GPU，覆盖主机准备、VRAM 容量估算、部署配置推荐、模型运行（PyTorch+Transformers、vLLM-XPU、SGLang-XPU、llama.cpp-SYCL）、基准测试、性能剖析及 CUDA 到 XPU 的代码迁移。技能不直接翻译 CUDA C++ 内核到 SYCL。通过 git clone 脚本、Claude Code 插件市场或 Gemini CLI 扩展安装到各类支持该规范的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 24+ 技能：setup/plan/run/benchmark/profile/migrate 五阶段
- 支持 PyTorch-XPU、vLLM-XPU、SGLang-XPU、llama.cpp-SYCL 四条运行栈
- 提供 CUDA 到 XPU 的代码评估与 PyTorch 移植技能
- 兼容 Claude Code、Cursor、Gemini CLI、OpenAI Codex 等多种 agent

## 适用场景

- 在 Intel Arc/Battlemage GPU 上部署和启动 Hugging Face 模型服务
- 对运行中的 vLLM/SGLang 服务做吞吐与延迟基准测试
- 用 VTune/unitrace 定位 GPU 推理慢的原因
- 把现有 CUDA PyTorch 项目评估并移植到 Intel GPU

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: A collection of Agent Skills for setting up, running, benchmarking, and profiling arbitrary Hugging Face safetensor
> L19: Format follows the Agent Skills specification.
> L86: ## Installing

## 星数曲线

```mermaid
xychart-beta
    title "intel/gpu-ai-skills 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-30"]
    y-axis "stars" 41 --> 55
    line [42, 43, 46, 42, 50, 51, 52, 53, 54, 54]
```

2026-10-27 42 → 2026-11-30 54（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d23ad1bd863b` · [字段定义](../../DATASET.md)*
