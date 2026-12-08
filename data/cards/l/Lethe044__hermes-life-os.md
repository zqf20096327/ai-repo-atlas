# Lethe044/hermes-life-os

⭐ 251 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lethe044/hermes-life-os) · 个人维护

**面向个人的本地优先生活记录 OS：追踪、计划并关联你的数据**

Local-first 的个人生活管理工具，覆盖情绪、睡眠、饮食、习惯、任务、日程、财务等 14 类追踪（L117-129），提供 395 个工具（L79），支持自然语言调用与命令行直用。关联引擎用纯 Python 标准库计算皮尔逊相关系数与滞后相关性（L145-159）。关键机制：所有工具可在无语言模型、无 API key 的 shell 下独立运行（L195-203）；AI 后端自动检测，支持本地 Ollama 或四类云端 key。提供 PyPI 安装、源码运行与 Docker 镜像三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 395 个生活管理工具，支持自然语言与纯 shell 两种调用方式
- 无 LLM 时全部工具仍可运行，数据本地加密可选、无需账号
- 纯标准库实现的相关引擎，含滞后 1-2 天的预测性相关性
- 支持 13 种演示模式：晨报、晚间回顾、周报、聊天等

## 适用场景

- 用一句话记录睡眠、饮食、情绪并追踪习惯打卡
- 让系统自动发现睡眠与情绪之间的关联模式
- 不用 AI 模型时通过命令行管理任务与日程

## 场景标签

 · 领域:个人效率/量化自我

## 证据(README 行号)

> L13: organised, and let an agent connect the dots. Local first, encrypted if you want, no account needed.
> L180: Works with four LLM backends - pick whichever you already have. The
> L197: Every tool also runs straight from the shell, with no language model and no API key:

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-life-os 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 235 --> 252
    line [236, 237, 239, 241, 242, 243, 244, 245, 246, 247, 246, 247, 248, 249, 251, 251]
```

2026-11-08 236 → 2026-12-08 251（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a9c77ee0b6e9` · [字段定义](../../DATASET.md)*
