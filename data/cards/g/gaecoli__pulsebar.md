# gaecoli/pulsebar

⭐ 5 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gaecoli/pulsebar) · [官网](https://github.com/gaecoli/pulsebar/releases/latest) · 个人维护 · 中文 README

**macOS 菜单栏系统监控工具，含 AI 用量统计与配额追踪**

纯 Swift 编写的原生单进程 macOS 菜单栏应用，提供系统监控（CPU/内存/磁盘/网络/温度/电池）、磁盘扫描清理、应用卸载、系统体检与硬件控制（DDC/CI 显示器、音频切换）。AI 部分：本地增量账本统计 Claude、Codex、Copilot、DeepSeek 等工具的用量、费用与配额进度条，支持每日预算告警。仅支持 Apple Silicon（macOS 14+），通过 curl 脚本、Homebrew 或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地增量账本统计 Claude/Codex/DeepSeek 等 7 种 AI 工具用量、费用与配额
- 纯 POSIX 流式磁盘扫描与安全缓存清理
- 单进程、无后台守护进程，README 标称约 16 MB 内存、2.1 MB 二进制
- 英文/简体中文双语切换与阈值告警（含 AI 日预算）

## 适用场景

- 在菜单栏监控 Mac 系统状态并清理磁盘空间
- 统计各 AI 编程工具的用量、配额与花费
- 批量卸载应用并清理残留文件
- 切换外接显示器输入源与亮度控制

## 场景标签

 · 领域:系统工具/macOS 桌面应用

## 证据(README 行号)

> L3: **A native, single-process macOS menu bar cockpit for system health, disk hygiene, hardware control, and AI usage.**
> L12: - **AI Usage & Quotas** — Local incremental ledger across **Claude, Codex, Antigravity, Copilot, DeepSeek, Muse, an
> L18: - **100% Local & Private** — Zero telemetry, zero analytics, zero background reporting.

## 星数曲线

```mermaid
xychart-beta
    title "gaecoli/pulsebar 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-31 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8272e71ae088` · [字段定义](../../DATASET.md)*
