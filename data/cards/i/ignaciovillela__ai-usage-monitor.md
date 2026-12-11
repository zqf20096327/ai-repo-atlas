# ignaciovillela/ai-usage-monitor

⭐ 3 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ignaciovillela/ai-usage-monitor) · 个人维护

**macOS/Windows 菜单栏工具：投影 Claude 5 小时用量窗口余量**

一款 macOS（Dock）与 Windows（系统托盘）应用，读取 Claude 用量并在 5 小时窗口重置前做概率投影，在图标上直接显示用量环、已过时间环与判定数字（耗尽概率或剩余分钟）。数据源有三种：默认读取 Claude Code 状态行的 rate_limits（无需登录）、内嵌 claude.ai 会话窗口、可选自托管服务器（Docker）。基于用户历史模拟 400 个未来场景给出耗尽概率与中位时间；面板提供图表、CSV 导入导出与 macOS 通知告警。UI 目前仅西班牙语，非官方工具，依赖 claude.ai 未公开端点，可能失效。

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

- 默认数据源读取 Claude Code 传给状态行的 rate_limits，无需 cookie 或 token
- 概率投影：基于用户历史模拟 400 个未来，输出耗尽概率、中位时间与 80% 区间
- 三种数据源：Claude Code / claude.ai 会话 / 可选 Docker 自托管服务器
- CSV 导入导出迁移历史，本地运行无遥测

## 适用场景

- Pro/Max 用户判断 5 小时窗口内会不会用尽 Claude 配额
- 重度使用 Claude Code 时提前收到 80%/90% 用量告警
- 跨设备迁移用量历史记录
- 自托管服务器集中查询用量并在浏览器查看

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L12: **AI Usage Monitor** is a macOS (Dock) and Windows (system tray) app that answers one question: *will I hit my Clau
> L14: - **Claude Code rate limits, no login:** it can read the `rate_limits` that Claude Code already passes to its statu
> L15: - **Projection, not just a gauge:** probability of hitting the limit, median time to exhaustion and an 80 % range, 

## 星数曲线

```mermaid
xychart-beta
    title "ignaciovillela/ai-usage-monitor 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3eab57f57b92` · [字段定义](../../DATASET.md)*
