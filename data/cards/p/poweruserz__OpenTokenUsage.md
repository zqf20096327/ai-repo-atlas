# poweruserz/OpenTokenUsage

⭐ 101 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/poweruserz/OpenTokenUsage) · [官网](https://opentokenusage.app) · 个人维护

**Windows 11 托盘应用：追踪 AI 编码工具的用量与限额**

驻留在 Windows 11 通知区的用量监控工具，读取本机已登录的 25 个 AI 编码工具（Claude Code、Codex、Cursor、Copilot 等）的使用数据，在托盘、任务栏条、桌面部件与屏幕边缘栏展示会话/周限额、重置时间、消耗速度、按项目的花费与告警通知。通过各工具本机已有的登录态读取数据，无需粘贴 API key；数据不出本机，提供仅回环的本地 HTTP API。需 Windows 11，安装器未签名（有 SmartScreen 提示），花费统计依赖 ccusage（需 Bun 或 Node.js）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本机登录态的用量，无需 API key，无遥测无服务器
- 托盘/任务栏条/桌面部件/边缘栏四种展示方式，支持多显示器
- 限额节奏预测、重置倒计时、异常 token 消耗告警
- 按项目/分支的用量与花费统计，支持 CSV 导出与 13 种货币

## 适用场景

- 同时使用多个 AI 编码订阅时集中查看各工具剩余额度
- 在限额耗尽前收到通知并判断节奏是否够用到重置
- 按仓库/分支统计团队或个人的 token 花费

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: A free, open-source Windows&nbsp;11 tray app that tracks your limits and spend
> L15: OpenTokenUsage sits in the notification area and reads your usage with the sign-in each tool already keeps on your 
> L74: - **Plugin-based.** Each provider is a small plugin, so adding one is easy. New providers arrive with app updates.

## 星数曲线

```mermaid
xychart-beta
    title "poweruserz/OpenTokenUsage 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-30"]
    y-axis "stars" 74 --> 103
    line [76, 78, 80, 81, 82, 83, 84, 87, 90, 94, 95, 96, 98, 100, 101, 101]
```

2026-12-01 76 → 2026-12-30 101（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `58a27d4bba17` · [字段定义](../../DATASET.md)*
