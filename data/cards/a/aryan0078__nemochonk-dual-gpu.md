# aryan0078/nemochonk-dual-gpu

⭐ 3 · Shell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/aryan0078/nemochonk-dual-gpu) · 个人维护

**在两张 12GB 显卡上运行 95B NemoChonk 模型的补丁与脚本集**

为 Strata 推理引擎提供补丁和构建/运行/测速脚本，使 Mistral 5 Nano 95B-A7B（NemoChonk，MXFP4_MOE 4-bit 量化）能在两张 RTX 3060（12GB×2）加 64GB RAM 的主机上运行，支持最多四个并发会话和图片输入。提供 download.sh 下载并校验模型分片、setup.sh 编译引擎（5-15 分钟）、run.sh 启动本地服务器（端口 8080，OpenAI 风格接口）。因专家权重超出显存，速度受 RAM 复制带宽限制；仅测试过 RTX 30 系显卡与 Linux。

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

- Strata 引擎补丁 + 构建/下载/运行全流程脚本（setup.sh、download.sh、run.sh）
- 两张 12GB 显卡 + 64GB RAM 跑 95B MoE 模型，支持 4 路并发会话与图片输入
- 附带基准测速脚本 report.py 与社区硬件上报机制
- 本机服务器暴露 OpenAI 风格接口 /v1，模型名 nemochonk

## 适用场景

- 在消费级双卡主机上本地运行 95B 大模型
- 本地部署支持多路并发与长上下文的聊天服务
- 复现并上报自己硬件上的推理速度数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: This is a patch for the Strata engine, with scripts to build it, run it and report your own speeds.
> L190: - Linux on a 64-bit Intel or AMD processor
> L242: 4. Open <http://127.0.0.1:8080> to chat, or use the OpenAI-style address `http://127.0.0.1:8080/v1` with the model

## 星数曲线

```mermaid
xychart-beta
    title "aryan0078/nemochonk-dual-gpu 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ae9a2235d41a` · [字段定义](../../DATASET.md)*
