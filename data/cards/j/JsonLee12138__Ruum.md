# JsonLee12138/Ruum

⭐ 15 · Rust · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/JsonLee12138/Ruum) · [官网](https://ruum.jsonlee12138.com/) · 个人维护 · 中文 README

**跨平台磁盘空间分析与清理工具，带 AI 助手与 MCP 服务器**

用 Rust 与 GPUI 构建的跨平台 treemap 磁盘分析器，支持 macOS/Linux/Windows。核心功能为交互式 treemap 浏览磁盘占用、扫描本地与远程 SSH 磁盘、非破坏性的标记-审查清理流程，并附带低开销的磁盘剩余空间 Watchdog、AI 清理助手和无头 stdio MCP 服务器（ruum mcp）。UI 与 CLI 自动本地化为英/中/日/韩四种语言。提供一键安装脚本、Homebrew、各发行版包、安装包与源码编译等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- treemap 可视化展示磁盘占用，支持按大小/文件数/时间切换视图
- 支持扫描本地磁盘与远程 SSH 服务器磁盘
- 内置 Disk Space Watchdog 与 AI 清理助手
- 提供 stdio MCP 服务器（ruum mcp）供 AI agent 调用

## 适用场景

- 找出是什么占满了磁盘空间并安全清理
- 通过 SSH 分析远程服务器磁盘占用
- 监控卷的剩余空间并及时得到提醒
- 把 ruum mcp 接入 AI agent 让其协助清理文件

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L9: **ruum** is a cross-platform treemap disk analyzer and cleanup companion for **macOS**, **Linux**, and **Windows**. 
> L126: This registers `/usr/local/bin/ruum` on macOS, `~/.local/bin/ruum` on Linux, or copies `ruum.exe` (along with sibl

## 星数曲线

```mermaid
xychart-beta
    title "JsonLee12138/Ruum 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 13, 15, 15]
```

2026-12-02 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d7797eee3cec` · [字段定义](../../DATASET.md)*
