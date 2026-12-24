# danielmiessler/LifeOS

⭐ 21,063 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/danielmiessler/LifeOS) · [官网](https://ourlifeos.ai) · 个人维护

**给个人用户的 AI 意图工程系统：向 AI 传达意图并核验输出**

LifeOS 以单个 skill 目录分发的 TypeScript/Bun 工具，安装在 Claude Code 之上运行。它把用户的使命、目标、信念等结构化为 TELOS 文件，每次任务时向 AI 注入意图，并用可验证标准（ISA）迭代核验输出。包含 22 个核心 skill、本地 Pulse 守护进程（语音通知、定时任务、仪表盘）、跨会话记忆 Cortex 与多模型 Council 机制。仅支持 macOS/Linux，需要已配置的 Claude Code，安装时要求用户同意其访问文件、shell 与账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 44.3 天,年发版 21,33 位贡献者
- 涨星:近 1 天 **+24**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 132(28 个 release)
- 平台:MACOS / LINUX · 协议:OLLAMA

## 能力要点

- TELOS 结构化文件捕获用户意图，并在每次任务中注入 AI
- The Algorithm 将模糊请求转为可验证 ISA 并迭代达成
- Pulse 本地守护进程提供语音通知、定时任务与仪表盘
- Council 向 Anthropic/OpenAI/Google/xAI 各一模型发起盲评与交叉质询

## 适用场景

- 让 AI 助手围绕我的个人目标执行并自检任务
- 管理跨机器的 AI 工作进程与定时任务
- 对同一问题做多模型盲评与交叉验证

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: **LifeOS** is the AI harness that moves you from your current state to your ideal state. Models are already extraor
> L57: - `lifeos` starts in the folder you ran it from and keeps your `ANTHROPIC_API_KEY` unless you set subscription-only
> L92: - A working Claude Code setup for the terminal install

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/LifeOS 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19874 --> 21159
    line [19981, 19996, 20018, 20228, 20390, 20470, 20606, 20662, 20713, 20750, 20780, 20803, 20834, 20868, 20889, 20904, 20921, 20930, 20946, 20959, 20978, 20989, 20996, 21016, 21037, 21045, 21052]
```

2026-11-25 19,981 → 2026-12-24 21,052（+1,071）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `de546d1709f7` · [字段定义](../../DATASET.md)*
