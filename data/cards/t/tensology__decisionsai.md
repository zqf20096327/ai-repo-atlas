# tensology/decisionsai

⭐ 17 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tensology/decisionsai) · [官网](https://decisions.tensology.com) · 组织维护

**本地优先桌面 AI 指挥中心：统一调度编码代理与模型**

面向桌面用户的本地优先命令中心，把已有编码代理（Claude Code、Codex、Cursor 等）与本地/云模型统一在一个工作区。三大板块：语音+屏幕共驾的 Basejump Live（本地 OCR，按键唤起）、跨代理的开发工作区（规划、看板、线程、视频剪辑）、Telegram/WebRTC 移动远程。共享记忆 MemPalace 供多代理共用项目上下文，四层护栏对不可逆操作要求确认，默认无遥测。支持 macOS/Windows/Linux 安装脚本或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Basejump Live 屏幕共驾：本地 OCR 定位与绿色圆环光标，鼠标触碰即让位
- MemPalace 本地共享记忆（127.0.0.1:8766）供 Claude Code、Codex、Cursor 等共用上下文
- Telegram + 内置 WebRTC 远程应用：实时查看屏幕、点击输入、内联审批代理操作
- 四层安全护栏，不可逆操作前要求确认，Esc 双击立即中止运行

## 适用场景

- 把多个编码代理的规划、工单和并行运行收进一个看板工作区
- 日常任务路由到免费本地模型，按需调用云端前沿模型控制成本
- 离开工位时通过 Telegram 继续监督和推进长时间编码任务

## 场景标签

`GUI 自动化` `编码 Agent` `语音 Agent` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L22: **Current version: 2.12.1.** DecisionsAI is a free, open-source, local-first command center for your AI tools, codi
> L28: DecisionsAI puts your whole stack under one roof with **zero vendor lock-in**. Keep the coding tools and models you
> L74: Quick questions stay in **Agents**. Larger software and media projects belong in **Development**, where your coding

## 星数曲线

```mermaid
xychart-beta
    title "tensology/decisionsai 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-31 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `734d37bf8500` · [字段定义](../../DATASET.md)*
