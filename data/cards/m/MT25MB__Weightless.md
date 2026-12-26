# MT25MB/Weightless

⭐ 5 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MT25MB/Weightless) · [官网](https://mt25mb.github.io/Weightless/) · 个人维护

**面向受限硬件蒸馏的轻量 LLM 及其数据流水线**

由本地教师模型蒸馏得到的紧凑语言模型（360M–800M），面向约束硬件运行，不做通用聊天，专注五类可校验任务：CLI 命令生成、严格 JSON 输出、正则构造、只读 SQL、POSIX 管道。仓库提供完整流水线：从本地 Ollama 端点生成合成数据、确定性过滤、LoRA 微调、量化导出、跨硬件档位的内存/速度/精度测量；输出经守护检查（允许列表、schema、re.compile 校验），无效回答重试后抛 GuardrailError。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类窄任务（CLI/JSON/正则/SQL/管道），每条生成数据需通过确定性校验器
- 七阶段流水线一条命令串联，支持 --mock 全离线运行与 PowerShell 封装脚本
- 跨硬件档位基准测量，基准快照可 diff 且拒绝把 pending 值当作数字
- Python SDK 与 weightless CLI，输出经 think 块剥离与守护检查

## 适用场景

- 在低端 CPU/边缘设备上生成单条 CLI 命令或严格 JSON
- 为窄任务蒸馏并量化自己的小模型
- 对两个模型版本的基准结果做回归对比

## 场景标签

`微调` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Weightless is a compact, open-source language model distilled from a stronger local teacher and built to run on cons
> L11: The repository ships the pipeline that builds and checks Weightless. It generates synthetic training examples from 
> L138: Every answer is stripped of think blocks and fences, then checked: one allow-listed CLI command with no shell chai

## 星数曲线

```mermaid
xychart-beta
    title "MT25MB/Weightless 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-25 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3ece2a6f7266` · [字段定义](../../DATASET.md)*
