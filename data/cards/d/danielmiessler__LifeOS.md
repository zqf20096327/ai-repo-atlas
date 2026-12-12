# danielmiessler/LifeOS

⭐ 20,904 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/danielmiessler/LifeOS) · [官网](https://ourlifeos.ai) · 个人维护

**面向个人的 AI 意图工程平台：把你的意图传递给 AI 并验证产出**

LifeOS 是构建在 Claude Code 之上的个人 AI 系统框架，定位为 intent engineering 平台：通过 TELOS 文件捕获用户的使命、目标与偏好，在每次任务中把意图传达给 AI，并按可验证标准核对输出。核心机制包括 The Algorithm 迭代循环、ISA 完成标准文档、Cortex 持久记忆、Pulse 本地守护进程（语音通知、定时任务、仪表盘）、Council 多模型交叉质询与 Fleet SSH 多机分发。以自包含技能目录分发，需 macOS 或 Linux 与可用的 Claude Code 环境，支持终端一行安装与 AI 引导安装，卸载可预览并保留用户数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 44.3 天,年发版 21,33 位贡献者
- 涨星:近 1 天 **+24**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 132(28 个 release)
- 平台:MACOS / LINUX · 协议:OLLAMA

## 能力要点

- TELOS 意图文件 + ISA 可验证完成标准，构成意图工程闭环
- 22 个 Core 技能开箱即用，发布共含 96 个技能，lifeos add 按需安装
- Council 向 Anthropic、OpenAI、Google 各一强模型盲询后交叉质询
- Cortex 类型化记忆跨会话持久（KNOWLEDGE/WORK/LEARNING）

## 适用场景

- 让个人 AI 助手按我的使命与偏好处理研究与写作任务
- 把模糊目标拆成可验证的标准并逐步推进
- 在多台机器上通过 SSH 分发 worker 执行任务
- 本地仪表盘查看通知、定时任务与个人数据

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **LifeOS** is the AI harness that moves you from your current state to your ideal state. Models are already extraor
> L57: - `lifeos` starts in the folder you ran it from and keeps your `ANTHROPIC_API_KEY` unless you set subscription-only
> L117: - **Skills** — A fresh install places the 22 Core skills, general-purpose ones for research, writing, development,

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/LifeOS 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 19771 --> 20990
    line [19872, 19889, 19897, 19913, 19919, 19932, 19941, 19951, 19957, 19970, 19981, 19996, 20018, 20228, 20390, 20470, 20606, 20662, 20713, 20750, 20780, 20803, 20834, 20868, 20889]
```

2026-11-13 19,872 → 2026-12-12 20,889（+1,017）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `66d0472ec4c0` · [字段定义](../../DATASET.md)*
