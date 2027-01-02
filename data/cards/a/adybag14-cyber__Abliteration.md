# adybag14-cyber/Abliteration

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/adybag14-cyber/Abliteration) · [官网](https://adybag14-cyber.github.io/Abliteration/) · 个人维护

**LLM abliteration 完整手册：方法、实验配置与可运行脚本合集**

面向 LLM abliteration（对模型权重做拒绝方向手术）的持续更新手册，收录 2024 Arditi 至 2025–2026 的方法（ORBA/COSMIC/SOM/SVD 等）、94 条一手论文记录、基准数据集注册表与可复现流程。工具链含 C++26 CLI（estimate/bake/hook/eval）、Rust 版 Abliteration Studio 与 Iced GUI、mistral.rs 推理后端；Python/C++ 材料作为历史参考保留。面向安全研究、固件 QA、渗透测试与低显存本地用户，提供 8GB GPU/低内存路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 94 条一手论文记录与 2024–2026 研究地图，按方法/配置/前沿组织
- C++26 CLI 提供 estimate/bake/hook/eval 操作符，附 Windows/Linux/macOS 预编译包
- 含三平台 nightly 压缩包下载、checksum-first 命令与 doctor/self-check 检查流程
- 提供 8GB GPU/低内存路径与 Ollama/LM Studio 用户入门流程

## 适用场景

- 对本地 Ollama/LM Studio 模型执行减少拒绝的操作流程
- 按课程学习从入门到前沿的 abliteration 全部方法
- 在授权渗透测试/固件分析中开展 agent 安全评估
- 复现低显存或量化模型上的 abliteration 实验

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Goal:** the most complete abliteration guide on the internet — every major **method**, **setup**, **bleeding-edge 
> L7: Living handbook for **LLM abliteration** (weight-level refusal-direction surgery) plus **agentic security** stacks f
> L9: **Native LFM3 workflow:** start with Abliteration Studio and its Rust toolkit, then follow the reproducible Rust tut

## 星数曲线

```mermaid
xychart-beta
    title "adybag14-cyber/Abliteration 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 34
    line [23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-12-04 23 → 2027-01-02 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `572af001761b` · [字段定义](../../DATASET.md)*
