# raoufb3n/claude-code-wrapped

⭐ 14 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/raoufb3n/claude-code-wrapped) · [官网](https://claude-code-wrapped-beta.vercel.app) · 个人维护

**为 Claude Code 用户生成年度使用统计的 Spotify Wrapped 风格图片**

一个 Claude Code 插件/CLI 工具：读取本地 ~/.claude/projects 目录下的会话日志 JSONL，统计全年 token 消耗（含输入、输出、缓存写入/读取拆分）、连续使用天数、高峰时段等，生成 1080×1920 Story 与 1080×1080 Post 两种尺寸、四种风格的分享卡片。数据不上传，全部本地处理。运行需 Node.js 18+；PNG 导出依赖已安装的无头 Chrome/Edge/Brave/Chromium，否则可用 index.html 手动下载。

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

- 读取本地 Claude Code 会话日志统计全年 token 与连续使用天数
- 四种卡片风格：Tokens Burned、Longest Streak、Model Twin、Top Artist
- 数据不上传，本地读取日志并输出到本地文件夹
- 可作为 npx 一行命令运行，也可作为 Claude Code 插件调用

## 适用场景

- 生成年度编码 AI 使用量总结图分享到社交平台
- 查看自己的 token 消耗构成与缓存读取占比
- 查看使用高峰时段与最常用模型、项目统计

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L17: Nothing is uploaded. The plugin reads `~/.claude/projects/**/*.jsonl` and writes files to a folder on your machine.
> L21: Have Node.js 18+ and some Claude Code history on this computer? Run:
> L29: ## Use it inside Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "raoufb3n/claude-code-wrapped 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 15
    line [6, 12, 14, 14]
```

2026-12-07 6 → 2026-12-12 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0b82518377cb` · [字段定义](../../DATASET.md)*
