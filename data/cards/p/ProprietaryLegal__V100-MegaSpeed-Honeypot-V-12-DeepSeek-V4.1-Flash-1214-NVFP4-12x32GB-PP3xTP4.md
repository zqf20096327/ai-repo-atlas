# ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) · [官网](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) · 组织维护

**在 12 张 V100 上本地运行 DeepSeek V4.1 Flash 的推理引擎与部署包**

PLI Labs 发布的模型服务包：在 12 张 V100-SXM2 32 GB（3 组 NVLink 板，PP3×TP4）上部署 DeepSeek-V4.1-Flash-1214，将 15,360 个路由专家以 4 bit 权重放入显存，支持最高 524,288 token 的上下文与最多 8 个并发会话。当前版本使用自研 Rust+CUDA 引擎，旧版基于 1Cat-vLLM（vLLM 的 SM70 分支）源码随仓库提供。脚本负责拉取权重（510/415 GB）、校验、打包并启动 127.0.0.1:8000 的服务，提供 OpenAI 与 Anthropic 风格 API。README 附基准与质量测试数据，并注明 510 GB 下载与完整打包流程尚未在脚本下验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Rust+CUDA 引擎，服务期间无 Python
- 12 张 V100 显存内承载全部 15,360 个路由专家（NVFP4/MXFP4）
- 提供 OpenAI 与 Anthropic 风格 API，支持长上下文与多会话
- 仓库含旧版 1Cat-vLLM 完整源码、内核与转换脚本

## 适用场景

- 在现有 V100 集群上部署 DeepSeek 长上下文推理服务
- 本地提供兼容 OpenAI/Anthropic 的 API 端点
- 复现或核对 README 中的吞吐与质量测试数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Since December 29, 2026 this build runs on our own engine**, the V100 Megaspeed Honeypot engine: one program in Ru
> L79: vLLM's OpenAI and Anthropic APIs. The engine is PLI Labs' copy of 1Cat-vLLM, the
> L96: You need twelve V100-SXM2 32 GB on three NVLink boards of four, an NVIDIA driver from 550 to 580, twelve processor 

## 星数曲线

```mermaid
xychart-beta
    title "ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-31 24 → 2027-01-01 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1b00133d01d2` · [字段定义](../../DATASET.md)*
