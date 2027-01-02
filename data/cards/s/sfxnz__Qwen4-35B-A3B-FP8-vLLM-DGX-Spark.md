# sfxnz/Qwen4-35B-A3B-FP8-vLLM-DGX-Spark

⭐ 6 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/sfxnz/Qwen4-35B-A3B-FP8-vLLM-DGX-Spark) · 个人维护

**在 DGX Spark 上以 vLLM 部署 Qwen4-35B-A3B-FP8 的一键服务方案**

面向单台 NVIDIA DGX Spark（GB10, sm_121, 128 GB 统一内存）的 Qwen4-35B-A3B-FP8 vLLM 推理服务配方：clone 后运行 run.sh 自动构建固定版本 Docker 镜像、下载 Hugging Face 权重并暴露 OpenAI 兼容 API。内置 1M 上下文、视觉、工具调用、结构化 JSON 与投机解码（默认 Apache-2.0 MTP k=1），附自定义 sm_121 FP8 内核、基准测试脚本与确定性/NLL/长文本验证流程；DFlash2 草稿模型因上游未声明许可仅为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git clone 后 ./run.sh 一键启动，暴露 OpenAI 兼容 API
- 默认投机解码使用模型内置 Apache-2.0 MTP 层，无外部草稿检查点
- 自定义 Blackwell sm_121 FP8 内核与 O_DIRECT 加载管线，支持 1M 上下文与 FP8 KV 缓存
- 内置基准测试脚本与确定性、NLL、长文本检索验证套件

## 适用场景

- 在 DGX Spark 本机跑通 Qwen4-35B-A3B-FP8 的 OpenAI 兼容推理服务
- 需要 1M 长上下文与视觉、工具调用能力的本地部署
- 按 README 提供的基准脚本复现吞吐与 TTFT 测量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: High-speed, 100% Apache-2.0 / MIT serving recipe for `Qwen/Qwen4-35B-A3B-FP8` on a single **NVIDIA DGX Spark (GB10, 
> L15: That's it. On first launch, `./run.sh` automatically builds the pinned Docker image (`qwen4-35b-a3b-fp8-vllm-1x-spa

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/Qwen4-35B-A3B-FP8-vLLM-DGX-Spark 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-25 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5ae6df57a802` · [字段定义](../../DATASET.md)*
