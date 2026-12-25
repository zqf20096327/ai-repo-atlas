# diimhaze/still

⭐ 5 · Rust · 推送 2026-12-15 · [GitHub](https://github.com/diimhaze/still) · [官网](https://diimhaze.github.io/still/) · 个人维护

**给 Windows/macOS/Linux 用户的跨平台系统清理工具**

基于 Rust 与 iced 界面的开源系统清理与维护应用：五档清理模式（临时文件、缓存、开发者构建产物、隐私数据等）、blake3 重复文件查找、应用卸载与残留清理、启动项管理、实时资源监控与任务栏小组件。安全机制包括只读扫描、删除前确认、路径复核与运行日志。可选接入本地 Ollama 提供智能推荐；Windows 需管理员权限执行部分卸载操作；macOS 首次启动需手动绕过未签名限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档清理模式覆盖缓存、开发者构建产物与隐私数据
- 重复文件查找基于 blake3，含本地 AI 智能推荐
- 应用卸载覆盖 WinGet、Flatpak/Snap 及 APT/DNF/Pacman
- 只读扫描与多重路径复核的安全删除机制

## 适用场景

- 定期清理各系统上的垃圾文件与缓存
- 卸载应用并查找残留文件
- 查找并去重磁盘上的重复与超大文件
- 管理启动项并监控实时资源占用

## 场景标签

 · 领域:系统工具/磁盘清理

## 证据(README 行号)

> L5: **Still is a free, open-source system cleaner and PC care app for Windows, macOS (Apple Silicon and Intel) and Linux
> L25: |Duplicate Finder|Finds identical files (blake3). Manual, Select All, or Smart Recommendation (local AI); always ke

## 星数曲线

```mermaid
xychart-beta
    title "diimhaze/still 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 3, 5, 5]
```

2026-12-17 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7cca5e48373d` · [字段定义](../../DATASET.md)*
