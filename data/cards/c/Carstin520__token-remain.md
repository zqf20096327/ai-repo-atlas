# Carstin520/token-remain

⭐ 71 · Swift · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/Carstin520/token-remain) · [官网](https://tokenremain.com) · 个人维护 · 中文 README

**macOS 菜单栏应用：追踪 27+ AI 编码工具的额度、重置时间与成本**

TokenRemain 是一款 Apache-2.0 的 macOS 菜单栏应用（macOS 14+，Apple 公证），在单一界面汇总 Claude Code、Codex、Cursor 等 27+ 工具的额度窗口、重置倒计时与当日成本，并提供配速预测、多账户管理与本地 token 用量统计（捆绑 ccusage 离线读取本地日志）。凭证只读、不刷新、不上传，API key 与 Cookie 存于本地 Keychain；可选的 iCloud 同步默认关闭且端到端加密。通过 DMG 安装，复用各工具已有登录，无需额外账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27+ 工具的官方额度窗口、进度条与重置倒计时汇总展示
- 配速预测：按当前用量估算是否会撑到重置并给出 ETA
- 捆绑 ccusage 离线统计 15+ 本地 agent 的 token 与成本，按官方牌价估算
- 凭证只读、存于本地 Keychain，无遥测、无账号

## 适用场景

- 同时使用多个 AI 编码工具时监控各账户额度何时耗尽
- 按天查看 token 用量构成与折算成本，配置订阅支出
- 在 iPhone/Apple Watch 小组件查看聚合额度

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5: **Your AI coding quota, always in the Mac menu bar.**
> L34: - **27+ tools side by side**: every official quota window with a progress bar, reset countdown and freshness; Overv
> L131: - **No account, no telemetry, no credential relay** — Quota queries go straight to each provider's official API; t

## 星数曲线

```mermaid
xychart-beta
    title "Carstin520/token-remain 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05"]
    y-axis "stars" 69 --> 74
    line [71, 73, 70, 71, 70, 71, 70, 71, 71]
```

2026-11-02 71 → 2026-12-05 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9102a83e818e` · [字段定义](../../DATASET.md)*
