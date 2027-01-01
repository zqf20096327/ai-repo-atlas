# myofficeyura/tokendeck

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/myofficeyura/tokendeck) · 个人维护

**本地优先的 AI 订阅额度仪表盘：实时跟踪用量**

绑定 127.0.0.1 运行的本地 Web 仪表盘，聚合 Claude Code、Codex、Antigravity 三个 AI 编码代理的订阅配额数据：读取官方 claude CLI、本地 Codex 会话 JSONL 文件与 agy CLI，展示 5 小时/周度双窗口剩余百分比、重置倒计时与燃尽率 ETA，共 8 条用量条。支持副手机只读面板（Wi-Fi QR/USB ADB）、PWA、CSV/JSON 备份导出、隐私模糊模式与 Windows 托盘。前提是相应 CLI 已安装并登录同一账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 Claude Code/Codex/Antigravity 的 5 小时与周度配额（8 条用量条）
- Tokenmeter 表盘同时显示用量、时间进度与当前消耗速度
- 副手机只读面板：Wi-Fi QR 或 USB ADB 连接
- 100% 本地：绑定 127.0.0.1，无登录/cookie/云遥测

## 适用场景

- 在重置前预警配额将耗尽，避免超额中断
- 把闲置手机变成常显的用量监控面板
- 跨多个 AI 编码代理统一查看订阅额度

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L3: **100% local-first live quota dashboard for Claude Code, Codex, and Antigravity — calm, clutter-free, zero guesswork
> L51: |Agent|Source|What Updates Automatically|
> L53: |**Claude Code**|Official `claude` CLI, the same data as its `/usage` screen (no prompt sent, no quota used). Optio

## 星数曲线

```mermaid
xychart-beta
    title "myofficeyura/tokendeck 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dffcc5b07523` · [字段定义](../../DATASET.md)*
