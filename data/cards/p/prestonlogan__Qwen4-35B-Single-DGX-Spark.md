# prestonlogan/Qwen4-35B-Single-DGX-Spark

⭐ 35 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/prestonlogan/Qwen4-35B-Single-DGX-Spark) · 个人维护

**在单台 DGX Spark 上以 vLLM 部署 Qwen4-35B-A3B 的运行配方**

面向持有 NVIDIA DGX Spark（GB10）设备的用户，提供运行 RadixArk/Qwen4-35B-A3B-NVFP4 检查点的完整配方：以 Docker Compose 启动 vLLM 服务并暴露 OpenAI 兼容 API，含投机解码配置（DFlash2 drafter / MTP）、GDN FP8 权重量化脚本、GB10 统一内存安全防护（GPU 利用率上限、页缓存清理）、能力自检脚本与冻结基准测试。README 记录了各工作负载的实测吞吐数字与版本锁定清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令启动：start.sh 完成权重准备与 Compose 启动，tools/check.py 逐项验证能力
- 投机解码可配置：默认 DFlash2 drafter，可切换内置 MTP 头或关闭
- GB10 统一内存安全机制：限制 GPU 内存利用率、启动前清理页缓存
- 提供基准与质量门（bench/ 带 sha256 冻结）及逐版本 changelog

## 适用场景

- 在一台 DGX Spark 上本地部署 262K 上下文的多模态 MoE 模型
- 需要 OpenAI 兼容 API 接入聊天、工具调用与图像输入
- 复现或对比该硬件上的推理吞吐与质量测试结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Serve RadixArk/Qwen4-35B-A3B-NVFP4
> L11: DGX Spark (GB10, Grace Blackwell, 128 GB unified memory)** with vLLM, exposed as
> L112: |Image|`vllm/vllm-openai:qwen4-arm64-cu132`|

## 星数曲线

```mermaid
xychart-beta
    title "prestonlogan/Qwen4-35B-Single-DGX-Spark 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1 --> 38
    line [4, 14, 17, 19, 23, 28, 29, 32, 35, 35]
```

2026-12-05 4 → 2026-12-18 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9a8cb377edad` · [字段定义](../../DATASET.md)*
