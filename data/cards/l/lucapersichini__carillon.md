# lucapersichini/carillon

⭐ 27 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lucapersichini/carillon) · 个人维护

**把 MoE 大模型拆到普通 CPU 电脑环形网络运行**

用 Rust 编写的研究原型：将 Qwen3.6-35B-A3B 混合专家模型的参数切分到 2/4/8/16 台无 GPU 的 x86-64 计算机组成的环上，每台机器持有每层的一部分权重，通过 butterfly 求和合成输出，节点上的 supervisor 自动发现 peers、复制并校验文件（SHA-256）、在成员进出时重建环。上层提供聊天界面与通过 OpenAI 兼容接口（127.0.0.1）接入的编码 agent `pi`。性能数字基于 16 台租赁云机与模拟 1 Gbit/s 网络，尚未在物理办公 PC 与 Windows 节点上运行真实模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无 GPU 需求：每个节点是普通 x86-64 机器，速度选项运行时自选
- 环形拓扑自动成形：supervisor 自动发现节点、校验文件并在 PC 加入/离开时重组
- 每台 PC 持有每层的份额，通过 butterfly 求和得到与原模型一致的输出（与 transformers 最大差 2.2e-6）
- 提供 OpenAI 兼容接口上的聊天界面与编码 agent，含 /ring 管理屏幕

## 适用场景

- 在没有 GPU 但有多台 PC 的环境里运行 35B 级 MoE 模型
- 通过本地 OpenAI 兼容接口把编码 agent 接到自建环形推理上
- 评估跨多台低成本机器的分布式 CPU 推理吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run a large language model on the PCs you already have.** Carillon splits a mixture-of-experts model across a *rin
> L12: - **A coding agent on top.** `pi` talks to the ring through an OpenAI-compatible
> L17: > Carillon is a research prototype, written in Rust (the crates keep the working name *Mesh-MoE*). It has run the r

## 星数曲线

```mermaid
xychart-beta
    title "lucapersichini/carillon 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28", "2027-01-01"]
    y-axis "stars" 5 --> 29
    line [7, 15, 17, 21, 22, 23, 24, 27, 27]
```

2026-12-14 7 → 2027-01-01 27（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7a01b4abb740` · [字段定义](../../DATASET.md)*
