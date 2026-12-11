# openchamber/openchamber

⭐ 13,644 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护 · 中文 README

**多端工作区：启动、审查并交付 AI 编码代理的工作**

基于 OpenCode 的开源工作区，用于运行和审查 AI 编码任务，覆盖桌面、Web/PWA、VS Code 与移动端。功能包括 Session Goals（逐轮检查结果并驱动代理继续工作直至完成）、Multi-run（同一任务最多发给五个模型并可用 Fusion 合并结果）、Changes Walkthrough 变更导览、预览中点选元素回传截图与报错、从 GitHub issue/PR 发起会话、QR 配对的端到端加密远程访问、定时任务与 token 用量/成本统计。桌面安装包内置 OpenCode CLI，CLI/Web 需 Node.js 24.14+。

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

## 能力要点

- Session Goals 使代理目标在关闭应用后继续推进
- Multi-run 同任务最多五个模型并行，Fusion 合并结果
- Desktop/Web/PWA/VS Code/iOS/Android 多端接续同一会话
- QR 一次性配对的端到端加密 Private Relay 远程访问

## 适用场景

- 把编码任务交给代理后跨设备查看进度并审查变更
- 同一任务并行跑多个模型比较产出并择优合并
- 从 GitHub issue/PR 发起会话并把失败检查回传给代理
- 按 cron 定时运行提示词驱动周期性代理工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **OpenChamber is an open-source workspace for running and reviewing AI coding work on desktop, web, VS Code, and mo
> L169: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 12769 --> 13723
    line [12848, 12887, 12910, 12927, 12973, 13014, 13036, 13068, 13103, 13135, 13164, 13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556, 13589, 13644, 13644]
```

2026-11-12 12,848 → 2026-12-11 13,644（+796）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `521d4ba2a3f7` · [字段定义](../../DATASET.md)*
