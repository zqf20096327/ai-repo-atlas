# extra2byte/qwen4-fast

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/extra2byte/qwen4-fast) · 个人维护

**单张 48GB GPU 上以约 2 倍 vLLM 速度运行 Qwen4-35B-A3B 的配方与补丁集**

仓库提供在一张 RTX 6000 Ada（48 GB）上用 vLLM 运行 Qwen4-35B-A3B 的启动配方、补丁系列、基准脚本与全部原始运行日志：加载时将官方 FP8 权重量化为 4-bit（NVFP4/MXFP4），结合 MTP 与 DFlash2 投机解码、int4 输出头与 sm_89 融合内核补丁，单流解码从 139 提升至 312 tok/s，64 并发合计 2,264 tok/s。代价是约 3% 的困惑度上升、需打补丁的 vLLM 镜像，且输出非位精确。面向需要本地部署该模型并调优吞吐的开发者。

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

- 8 个环境配方覆盖单用户、多用户与 24 GB 显卡的配置组合
- MTP-2/MTP-1 调度与 DFlash2 草稿模型（5 层，约 0.8 GB）投机解码
- vLLM 补丁系列：int4 输出头与 sm_89 融合 hyper-connection 内核
- results/ 目录保存每次运行的原始基准与质量日志

## 适用场景

- 在单张 48 GB GPU 上本地部署并加速 Qwen4-35B-A3B 推理服务
- 复现或扩展 4-bit 加载时量化与投机解码的吞吐基准
- 为 24 GB 显卡选择文本或含图配置运行该模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: This repository holds the launch recipes, a patch series for vLLM, the benchmark scripts, and the raw
> L56: The approach is HyperQwen's, ported to Qwen4. This is an independent
> L102: The base image is the tag `vllm/vllm-openai:qwen4`. The series is cut against vLLM

## 星数曲线

```mermaid
xychart-beta
    title "extra2byte/qwen4-fast 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-05 7 → 2026-12-06 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4fe8d1c56098` · [字段定义](../../DATASET.md)*
