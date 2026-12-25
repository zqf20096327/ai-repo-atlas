# linjunsu/token-lite

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/linjunsu/token-lite) · 个人维护 · 中文 README

**给多 AI 工具重度用户的本地 token 用量与额度桌面监控**

用 Rust 编写的本地优先桌面监控工具，只读扫描 Claude Code、Codex、Antigravity、DSH、ZCode 五款 AI 工具的本地会话日志与数据库，统计 Token 用量、缓存命中率与扣除首字等待的纯吐字速度，并每 60 秒拉取三家官方剩余额度展示重置倒计时。主/子会话自动归并，增量游标只重算变更日期。提供 Windows 10/11 单文件可执行（约 4.4MB）与 macOS dmg，支持源码构建；除额度接口外零外网请求，原始日志零写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读扫描 5 款 AI 工具本地日志，SQLite WAL 增量账本压冷启动到秒级
- Win11 原生任务栏嵌入（Win32 Shell_TrayWnd + GDI+）与三边贴边弧形小条
- 主/子会话归并、逐条缓存命中率与扣首字 TTFT 的纯吐字速度
- 三家官方剩余额度与重置倒计时，Claude Code 状态栏脚本可选直读

## 适用场景

- 在同一桌面常驻查看多家 AI 工具的剩余额度与重置时间
- 统计本地会话的真实吐字速度与缓存命中率
- 排查多智能体主/子会话的 Token 花销分布

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L4:  轻量级、本地优先的 AI 用量与额度桌面监控工具（Windows &amp; macOS）
> L23: **Token Lite** 专为重度多 AI 工具开发者打造。面对动辄上万份本地会话日志与臃肿的常驻监控软件，它采用 **Rust + 增量书签扫描 + SQLite 预聚合**，在不改动任何原始日志的前提下，把冷启动同步压到秒
> L78: ## 支持的 AI 工具

## 星数曲线

```mermaid
xychart-beta
    title "linjunsu/token-lite 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8acb9c5b90ef` · [字段定义](../../DATASET.md)*
