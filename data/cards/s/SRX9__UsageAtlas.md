# SRX9/UsageAtlas

⭐ 21 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SRX9/UsageAtlas) · [官网](https://usageatlas.com/) · 个人维护

**桌面仪表盘：统一追踪 14 款 AI 编码工具的用量与限额**

Electron 桌面应用，读取本地活动文件并复用已登录会话，聚合 Codex、Claude、Cursor、OpenCode 等 14 款 AI 编码工具的 token 用量、配额与余额，展示今日容量表、按小时活动与周热力图，支持 7/30/90 天按项目、会话、模型回溯，并在触达限额前发出原生通知。本地追踪无需账号；可选免费账号做云备份与跨机恢复。提供 Windows/macOS/Linux 安装包，也可用 Bun + Node.js 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 14 款工具的用量、配额与余额，本地读取无需账号
- Cursor 集成提供 90 天逐请求 token、模型与费用历史
- 限额前触发系统原生通知；数据存于本地密封历史库
- 渲染进程沙箱化，凭据存于操作系统加密存储

## 适用场景

- 同时使用多个 AI 编码工具时在一个界面查看剩余额度
- 接近用量上限时收到提醒，避免工作中断
- 换电脑前把使用历史云备份并在新机恢复

## 场景标签

 · 领域:开发工具/用量监控

## 证据(README 行号)

> L5:  One desktop dashboard for your AI coding usage.
> L6:  Track AI coding history, allowances, and balances across 14 tools. No UsageAtlas account required.
> L42: UsageAtlas reads local activity and reuses supported tool sign-ins. Providers that require an API key or session ca

## 星数曲线

```mermaid
xychart-beta
    title "SRX9/UsageAtlas 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-24 14 → 2026-12-23 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c2935a4777e7` · [字段定义](../../DATASET.md)*
