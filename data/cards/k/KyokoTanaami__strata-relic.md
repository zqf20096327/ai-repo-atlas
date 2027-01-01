# KyokoTanaami/strata-relic

⭐ 108 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KyokoTanaami/strata-relic) · 个人维护

**让 12 GB RTX 3060 在 Windows 上高吞吐运行 Qwen4-35B-A3B 的 Strata CUDA 补丁**

Strata 推理引擎的自定义 CUDA 分支，将 MoE 模型的专家与 Engram 数据分布到 VRAM、系统内存与 SATA SSD 三层存储，并提供 Windows 预编译 ZIP 与 Linux 源码构建两条路径。补丁覆盖 37 个文件，改动包括 SSD/RAM/VRAM 数据搬运、DFlash2 投机解码草稿、IQ3_S AVX2 量化内核与 Ampere GPU 路径。附带 WebUI、OpenAI 兼容 API 与 Anthropic Messages API 服务，README 以基准数据表记录各配置的吞吐结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 预编译 ZIP 内置 Python、cuBLAS 与 WebUI/API 服务，无需另装 CUDA Toolkit
- 本地暴露 OpenAI 兼容与 Anthropic Messages 两套 API 端点
- 补丁覆盖数据搬运、DFlash2 草稿、AVX2 量化内核等 37 个文件
- 附 16 组提示词的三方引擎对比与 512K 上下文召回检查数据

## 适用场景

- 在消费级 12 GB 显卡上本地运行大参数 MoE 模型
- 为 Open WebUI、SillyTavern、Claude Code 等客户端提供本地 API
- 在无 fast-math 条件下复现带基准凭据的推理吞吐

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: A custom CUDA fork of Strata built to run Qwen4-35B-A3B at high throughput across GPU VRAM, system RAM, and a regula
> L18: |OpenAI-compatible API (Open WebUI, Hermes Agent, SillyTavern, Cline, etc.)|`http://127.0.0.1:8080/v1`|
> L19: |Anthropic Messages API (Claude Code, etc.)|`http://127.0.0.1:8080/v1/messages`|

## 星数曲线

```mermaid
xychart-beta
    title "KyokoTanaami/strata-relic 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 109
    line [90, 97, 108]
```

2026-12-30 90 → 2027-01-01 108（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4049364cd41f` · [字段定义](../../DATASET.md)*
