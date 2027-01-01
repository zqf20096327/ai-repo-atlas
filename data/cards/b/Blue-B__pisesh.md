# Blue-B/pisesh

⭐ 13 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Blue-B/pisesh) · [官网](https://www.npmjs.com/package/pisesh) · 个人维护 · 中文 README

**给 pi coding-agent 用户做会话收藏、搜索与恢复的 TUI 工具**

单文件 Node 脚本（约 1,600 行、零依赖）构建的键盘驱动 TUI，管理 pi coding-agent 的历史会话：支持星标收藏（存于全局 JSON）、按 id/项目/首条用户提示/自定义标题搜索、Tab 切换 Today/Here/All 标签、[NOW] 徽标标记当前会话。可通过 `e` 手动重命名、`g` 调用所选模型生成标题（最多发送 16 KB 会话文本，可能产生 provider 费用）、`p` 修改恢复时的工作目录。既可作为 pi 扩展（/sesh 命令，经 ctx.switchSession() 切换），也可作为独立 CLI 运行，需 Node.js ≥ 18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 星标收藏、即时搜索与 [NOW] 徽标的键盘驱动 TUI
- 可作为 pi 扩展（/sesh）或独立 CLI 两种运行方式
- 单文件零依赖，无构建步骤、无原生模块，支持 Node 18+
- CJK 感知的显示宽度计算，中韩日标题列对齐

## 适用场景

- pi 会话积累数十条后快速找到并恢复目标会话
- 按当前项目目录过滤只看本项目的会话线程
- 为常用会话手动命名或用模型自动生成标题
- 脚本中批量列出/星标会话（--list/--json/--star）

## 场景标签

 · 领域:开发者工具/终端工具

## 证据(README 行号)

> L11: **Bookmark, search, and resume pi coding-agent sessions with a fast keyboard-driven TUI.**
> L48: pisesh is a **single-file Node script** (no dependencies, ~1,600 LoC) that gives you everything `pi --resume` doesn
> L76: `/sesh` does not start a second pi process. The picker returns the selected session and options to the extension, w

## 星数曲线

```mermaid
xychart-beta
    title "Blue-B/pisesh 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-16", "2027-01-01"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-03 11 → 2027-01-01 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `96e7eb463c06` · [字段定义](../../DATASET.md)*
