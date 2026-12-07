# openchamber/openchamber

⭐ 13,556 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护

**多端 AI 编码工作区：启动、审查并跨设备接力 agent 任务**

基于 OpenCode 的开源工作区，用于运行与审查 AI 编码工作，覆盖桌面、Web/PWA、VS Code、iOS/Android 与 CLI。关键机制包括：Session Goals 让 agent 持续工作至目标完成或触发上限；Multi-run 同任务最多交由五个模型并行执行并以 Fusion 合并结果；Changes Walkthrough 将大 diff 生成分步讲解；Preview 支持点选页面元素将截图与浏览器错误发给 agent；支持 Scheduled 定时任务、QR 码配对的 Private Relay 端到端加密远程连接。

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

- Session Goals 持续驱动 agent 直至达成、受阻或达上限
- Multi-run 多模型并行会话与 Fusion 结果合并
- Changes Walkthrough 将大 diff 转为分步 AI 讲解
- QR 码配对的端到端加密 Private Relay 远程访问

## 适用场景

- 远程/移动端检查与推进 agent 编码任务
- 对同一任务并行测试多个模型并择优合并
- 定时执行日常编码/维护类 prompt 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **OpenChamber is an open-source workspace for running and reviewing AI coding work on desktop, web, VS Code, and mo
> L167: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11981 --> 13699
    line [12124, 12702, 12795, 12814, 12848, 12887, 12910, 12927, 12973, 13014, 13036, 13068, 13103, 13135, 13164, 13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556]
```

2026-11-07 12,124 → 2026-12-07 13,556（+1,432）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b4a8d7b59d6a` · [字段定义](../../DATASET.md)*
