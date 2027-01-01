# dongioia/rk3588-npu

⭐ 11 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dongioia/rk3588-npu) · 个人维护

**RK3588 NPU 主线 Linux 本地 LLM 推理方案与实验记录**

在 ROCK 5B+（RK3588）上用主线 Linux 的开源 Rocket 驱动运行语言模型：NPU 跑 Qwen3.5 4B 四比特量化，四个 A76 核跑 GGUF 模型，Mali-G610 经 Vulkan 参与部分投影计算，通过本地 OpenAI 兼容 HTTP 服务对外提供推理。附带 21 个内核补丁、权重重校准流程、速度与质量评测脚本，以及完整的复现步骤。当前需手工启动 NPU 会话，未验证无人值守运行，仅在一块 24 GB 板上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NPU 服务：Qwen3.5 4B 4-bit 权重分布于三个 NPU 核，OpenAI 兼容本地 HTTP 服务
- 主内核 Linux 7.4 加 21 个补丁，未修改的主线内核尚不能启动 NPU 引擎
- 权重重校准（意/英/Shell 文本），另提供 V100 上自行重校准流程
- 评测脚本覆盖速度测量与 89 题意/英质量考试，Shell 答案在 Docker 容器中评测

## 适用场景

- 在 ROCK 5B+ 上复现 NPU 本地 LLM 推理环境
- 为 RK3588 主线内核 NPU 支持做实验与验证
- 本地运行意大利语/英语的小型推理服务
- 对比 NPU 与 CPU 在不同模型上的速度与质量

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: I run language models on a ROCK 5B+ (RK3588, 24 GB) with the open Rocket driver from mainline Linux. The NPU runs Qw
> L13: |NPU service|Works. Qwen3.5 4B with 4-bit weights on three NPU cores, behind a local OpenAI-compatible HTTP server.
> L24: |Summaries, extraction, questions, tool calls|Qwen3.5 4B W4A8|NPU|42–45 of 58 tasks correct, 12 s per request on av

## 星数曲线

```mermaid
xychart-beta
    title "dongioia/rk3588-npu 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-12-26 9 → 2027-01-01 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `95b7d291aab8` · [字段定义](../../DATASET.md)*
