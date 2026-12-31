# HuckleR2003/PC_Workman_HCK

⭐ 78 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/HuckleR2003/PC_Workman_HCK) · [官网](https://pcworkman.dev) · 个人维护

**本地离线的 Windows 电脑健康监控与解释助手**

面向 Windows 用户的系统监控桌面程序：实时跟踪 CPU/GPU/RAM、温度、电压与进程，基于用户自身历史学习各负载下的正常基线（Welford 累积器、SPC 控制限），并以自然语言解释变慢原因。内置离线助手 hck_GPT，规则引擎回答已知意图，可选本地 Ollama 处理开放式问题，支持英语/波兰语。免安装 ZIP 发行，另上架 Microsoft Store；开发者可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hck_GPT 离线助手：335 类问题（英/波双语），无 API key、无云端 LLM
- 按工作负载学习温度/电压基线（Welford 在线累积、Nelson 规则）
- 593 硬件件离线库做升级适配判断（CPU/GPU/主板/内存）
- 主动告警、启动项/服务回滚、游戏内叠加层与逐游戏瓶颈分析

## 适用场景

- 问『我的电脑为什么现在变慢』并得到具体解释
- 排查某进程是否可疑、GPU 在游戏中是否吃满
- 计划换硬件时判断 CPU/主板/内存兼容性
- 记录并对比自己电脑的历史性能基线

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L32: **335 kinds of question answered in English and Polish. The assistant runs 100% on your machine, no API key, no clo
> L131: - **Hybrid Engine**: rule-based responses for known intents, an optional local Ollama model for open-ended questio

## 星数曲线

```mermaid
xychart-beta
    title "HuckleR2003/PC_Workman_HCK 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 74 --> 79
    line [75, 76, 77, 78, 78]
```

2026-12-02 75 → 2026-12-31 78（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `54d5bf58a455` · [字段定义](../../DATASET.md)*
