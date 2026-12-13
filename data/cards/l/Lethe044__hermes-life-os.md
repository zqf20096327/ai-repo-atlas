# Lethe044/hermes-life-os

⭐ 252 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Lethe044/hermes-life-os) · 个人维护

**本地优先的个人生活管理 OS：记录情绪睡眠习惯并让 Agent 连接数据**

基于 NousResearch Hermes Agent 框架构建的个人生活管理工具，提供 456 个工具覆盖情绪、睡眠、营养、习惯、任务、财务、物品、宠物、车辆等 14 类记录，通过自然语言调用工具读写个人数据；按 07:00/12:00/18:00/23:00 定时生成简报，含 Pearson 相关与滞后相关分析（纯 Python 标准库实现）。支持四种 LLM 后端自动检测，也可完全脱离语言模型从 CLI 直接运行全部工具。提供 PyPI 包、源码运行与 Docker 镜像三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 456 个工具覆盖生活记录、任务规划、财务、物品追踪等场景
- 支持 Ollama/OpenAI/Anthropic/OpenRouter 四种后端自动检测，可无 API key 本地运行
- Pearson 与滞后（1-2 天偏移）相关分析，纯 Python 标准库无外部依赖
- 全部工具可经 CLI 无模型直接运行，另有 Docker 镜像与 docker compose 本地 Ollama 组合

## 适用场景

- 用自然语言记录情绪、睡眠、饮食并让 Agent 找出其中的关联模式
- 每天固定时段收到基于个人数据的简报与每周复盘
- 不用 AI 模型时，直接用命令行管理任务、日程与物品清单

## 场景标签

 · 领域:个人效率/量化自我

## 证据(README 行号)

> L12: **The personal OS that grows with you.** Track how you feel, plan your day, keep your life
> L207: ### Use it without an AI model
> L209: Every tool also runs straight from the shell, with no language model and no API key:

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-life-os 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13"]
    y-axis "stars" 240 --> 253
    line [241, 242, 243, 244, 245, 246, 247, 246, 247, 248, 249, 251, 252, 252]
```

2026-11-14 241 → 2026-12-13 252（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8350edaa41b8` · [字段定义](../../DATASET.md)*
