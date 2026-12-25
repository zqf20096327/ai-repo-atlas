# sfxnz/GLM-5.3-Flash-NVFP4-vLLM-2x-DGX-Spark

⭐ 22 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sfxnz/GLM-5.3-Flash-NVFP4-vLLM-2x-DGX-Spark) · 个人维护

**在两台 DGX Spark 上以 vLLM 部署 GLM-5.3-Flash NVFP4 的配方**

一份部署配方（recipe）仓库：指导在两台 NVIDIA DGX Spark（GB10）节点上以张量并行 2 运行 GLM-5.3-Flash NVFP4 量化模型，服务 262k–327k 上下文。通过五层 Dockerfile 链对 vLLM 官方镜像打 sm_121 补丁，接入 DFlash2 1B 块扩散起草模型做无损投机解码，并提供 INT8 目标权重组、自适应校验、kpool 修复等开关。README 附三机实测解码速度表、质量分层验证、已尝试并回退的优化项及完整实验证据目录。需要双节点 QSFP RoCE 互联、SSH 与 HF token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层 Docker 镜像链（v8–v13）为 sm_121 打补丁并支持回滚到 v11
- 默认接入 DFlash2 块扩散起草模型（7 投机 token），解码无损
- 提供带实测数据（tok/s、TTFT、验收长度）的性能基准表与证据文件
- 每项优化有独立开关（GLM53_* 环境变量），未设置时行为等同 v11

## 适用场景

- 在两台 DGX Spark 上以 TP=2 本地部署 GLM-5.3-Flash NVFP4
- 复现实测解码基准并按证据调整投机解码参数
- 需要长上下文（26万+ token）本地推理服务的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Serve nvidia/GLM-5.3-Flash-NVFP4 across two NVIDIA DGX Spark (GB10) nodes at tensor-parallel 2.
> L89: The v8 Dockerfile starts from `vllm/vllm-openai:glm53-flash-arm64-cu130` and applies the sm_121 patches (NoPE FA2 b

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/GLM-5.3-Flash-NVFP4-vLLM-2x-DGX-Spark 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5254634f5a38` · [字段定义](../../DATASET.md)*
