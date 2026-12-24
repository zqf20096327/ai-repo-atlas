# srvskr1/stellenpilot

⭐ 21 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/srvskr1/stellenpilot) · [官网](https://stellenpilot.dev) · 个人维护

**德国求职者的本地 AI 求职平台：匹配打分并生成 CV**

面向德国求职市场的求职分析与应用平台：每日从 7 个招聘板和约 200 个公司官网采集职位、去重、按 CV 打分 0-100，为高匹配职位生成 Word/PDF 格式的 CV 与求职信，含 Gmail 同步、面试准备、申请看板与求职分析。内置 AI 运行在本地（llama.cpp + Qwen3.5 模型），带 truth guard 拒绝 CV 无依据的句子；也可改用 Ollama 或云端模型。提供 Windows/Mac 安装包、Homebrew 与 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动采集 7 个招聘板与约 200 个公司职位页并去重
- 按 CV 对职位打分 0-100 并生成 CV 与求职信（Word/PDF）
- truth guard 拒绝 CV 无法支撑的陈述
- 内置本地 AI（llama.cpp + Qwen3.5），数据不出本机，支持切换 Ollama/Claude/OpenAI

## 适用场景

- 在德国求职时自动追踪新职位并了解自身 CV 差距
- 为匹配职位生成基于真实经历的 CV 和求职信
- 通过看板与统计掌握申请进度与回复率

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Job analytics and AI job matching in one platform. Its agents find the jobs that fit you, show why your CV misses th
> L48: * **Private.** The built in AI runs on your computer. Your CV never leaves it.
> L75: MIT, see LICENSE. Credits for ideas and data are in NOTICE.md. The built in AI uses llama.cpp (MIT) and Qwen3.5 mod

## 星数曲线

```mermaid
xychart-beta
    title "srvskr1/stellenpilot 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 12 --> 22
    line [13, 14, 15, 17, 18, 19, 20, 21, 21]
```

2026-11-25 13 → 2026-12-24 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3341df2a0a50` · [字段定义](../../DATASET.md)*
