# yunwei37/modelos

⭐ 118 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yunwei37/modelos) · [官网](https://arxiv.org/abs/2612.35986) · 个人维护 · 中文 README

**让 GPU 机器直接启动即提供 LLM HTTP 服务的裸机操作系统**

用 Rust 编写的面向模型的操作系统：无进程、无用户态、无文件系统，内核直接管理的对象是模型权重、KV 缓存、专家与 GPU 程序，从 ring 0 驱动 GPU，并在单核上完成 NIC 轮询、TCP/HTTP 解析、tokenization、批调度与 GPU 发射，对外提供 HTTP/SSE 推理接口。核心机制包括以 Image/Instance 替代进程、以 Step 替代调度器、16 个可插拔 OS Unit、统一的 HTTP 调参 API 以及带回滚的可逆变更控制器，支持 Agent 对参数、策略乃至整个 OS 镜像的递归自改进实验。需要裸机或 GPU 直通的 KVM 虚拟机；仅见 NVIDIA 硬件上的实测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单核 ring 0 完成 NIC/TCP/HTTP/tokenizer/GPU launch 全链路
- 16 个可插拔 OS Unit 与统一 HTTP 调参 API（58 个参数）
- 变更控制器先写 undo 步骤，实验失败可回滚
- 支持 Agent 替换参数、策略与整 OS 镜像的可逆自改进

## 适用场景

- 在 GPU 机器上启动即获得模型推理服务
- 让 Agent 在真实流量上做可回滚的调参实验
- 单卡承载多个模型并按需借用显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: ModelOS is an operating system built for models, written in Rust. It has no
> L16: unchanged from production binaries (cuBLAS, Strata, SGLang), and answers
> L25:  RSI loop of four stages joined in a circle. Faster OS, so models run faster: a Control Interface over HTTP, with a

## 星数曲线

```mermaid
xychart-beta
    title "yunwei37/modelos 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 93 --> 119
    line [95, 98, 100, 104, 107, 108, 111, 112, 114, 115, 116, 117, 117]
```

2026-12-04 95 → 2027-01-02 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `213170dc0422` · [字段定义](../../DATASET.md)*
