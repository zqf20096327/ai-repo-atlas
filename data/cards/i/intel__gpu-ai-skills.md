# intel/gpu-ai-skills

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/intel/gpu-ai-skills) · 组织维护

**在 Intel GPU 上部署、测试、分析 HF 模型的 Agent 技能集**

Intel 维护的一组遵循 Agent Skills 规范的技能包，面向使用 Intel Arc/Battlemage 独显（XPU）的开发者：通过自然语言提示驱动 AI 助手完成主机准备、VRAM 适配估算、模型部署、基准测量与性能剖析。覆盖 PyTorch+Transformers、vLLM-XPU、SGLang-XPU、llama.cpp-SYCL 四条运行栈，并含 CUDA→XPU 代码迁移评估与改写。通过 git clone 加 install.sh、Claude Code 插件市场或 Gemini CLI 扩展安装，可分发到多个 agent 的 skills 目录。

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

- 覆盖部署全流程的 20+ 技能：系统准备、适配估算、运行、基准、剖析、迁移
- model-can-it-fit 从 HF config.json 估算 VRAM（拒绝 diffusion 模型）
- 支持 Claude Code、Cursor、Gemini CLI、OpenAI Codex 等 Agent Skills 标准兼容 agent
- 集成 Intel VTune、Prometheus+Grafana 监控与 unitrace 内核级剖析

## 适用场景

- 在 Intel Arc GPU 上部署并服务 Hugging Face 模型
- 测量 vLLM/SGLang 服务的 TTFT、吞吐与 prefix-cache 命中率
- 定位模型推理慢的原因（host/CPU-GPU 拷贝/GPU 内核）
- 评估并迁移现有 CUDA PyTorch 项目到 Intel GPU

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: A collection of Agent Skills for setting up, running, benchmarking, and profiling arbitrary Hugging Face safetensor
> L19: Format follows the Agent Skills specification.
> L87: ## Installing

## 星数曲线

```mermaid
xychart-beta
    title "intel/gpu-ai-skills 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-09"]
    y-axis "stars" 49 --> 56
    line [50, 51, 52, 53, 54, 55, 55]
```

2026-11-08 50 → 2026-12-09 55（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d4c4e09998f9` · [字段定义](../../DATASET.md)*
