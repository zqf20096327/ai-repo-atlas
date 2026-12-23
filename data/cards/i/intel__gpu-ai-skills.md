# intel/gpu-ai-skills

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/intel/gpu-ai-skills) · 组织维护

**给开发者的 Agent 技能集：在 Intel GPU 上运行/测试/剖析模型**

Intel 官方维护的一组 Agent Skills（SKILL.md 格式，遵循 Agent Skills 规范），覆盖五个环节：主机准备（xpu-smi、Level Zero、Docker 配置）、部署前评估（VRAM 估算、配置推荐）、运行模型（PyTorch-XPU、vLLM-XPU、SGLang-XPU、llama.cpp-SYCL 四条栈）、基准测试（TTFT/TPOT/吞吐）与剖析（torch.profiler、unitrace、VTune），另含 CUDA 到 XPU 的代码移植技能。通过 git clone 脚本安装到 Claude Code、Gemini CLI、Cursor 等 Agent 的技能目录后，用自然语言向助手提问触发。仅覆盖 decoder-only LLM/MoE/VLM 与 diffusers 图像/视频模型；不翻译 CUDA C++ 内核。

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

- 四条运行栈：PyTorch-XPU、vLLM-XPU、SGLang-XPU、llama.cpp-SYCL
- 从 HF config.json 估算 VRAM 判断模型能否装下
- vLLM/SGLang 服务器基准测试（TTFT、TPOT、prefix-cache 命中率）与 VTune 内核级剖析
- install.sh 可一次安装到检测到的所有 Agent 技能目录

## 适用场景

- 在 Intel Arc/Battlemage GPU 上部署并调优 LLM 推理服务
- 对比 PyTorch/vLLM/SGLang 在同一 XPU 卡上的推理速度
- 把现有 CUDA PyTorch 项目评估并移植到 Intel GPU
- 为 Intel GPU 主机搭建 Prometheus+Grafana 监控

## 场景标签

`编码 Agent` `模型评测` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L17: A collection of Agent Skills for setting up, running, benchmarking, and profiling arbitrary Hugging Face safetensor
> L89: These skills work with any agent that supports the Agent Skills standard,
> L21: **How it works.** Install the skills, then ask your AI assistant in plain English. The five steps below match the t

## 星数曲线

```mermaid
xychart-beta
    title "intel/gpu-ai-skills 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 51 --> 59
    line [52, 53, 54, 55, 56, 58, 58]
```

2026-11-24 52 → 2026-12-23 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fbae773b20c5` · [字段定义](../../DATASET.md)*
