# DogukanK/wrapped-for-claude

⭐ 3 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/DogukanK/wrapped-for-claude) · [官网](https://wrapped.kurnaz.dev/) · 个人维护

**为 Claude 用户生成本年度使用数据回顾故事（Wrapped 风格）**

一个 CLI 工具：扫描本机的 Claude Code 数据文件（stats-cache、history、transcripts 等）与 claude.ai 导出，统计小时数、连续使用天数、高频工具、徽章等，在浏览器中播放成可分享的年度故事与卡片。默认本地运行（Node.js 零依赖或 Homebrew 预编译二进制），分享链接仅上传 AES-256-GCM 加密摘要且 24 小时后删除。非官方粉丝项目；受 Claude Code 默认 30 天转录清理影响，部分全年指标受限。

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

- 单命令 npx wrapped-for-claude，本地解析零依赖，无二进制下载
- 支持 skill、slash command、MCP server、Claude Code 插件四种接入方式
- 默认不上传原始数据；分享摘要端到端加密且服务器 24 小时删除
- 提供 --dry-run 预览将分享的聚合 JSON、--offline 本地服务页面

## 适用场景

- 查看自己一年在 Claude Code 上的使用统计和成就徽章
- 生成可分享的年度使用卡片与 16:9/9:16 视频
- 通过 /wrapped 技能在 Claude Code 内直接生成回顾

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: Wrapped for Claude
> L3:  Your year with Claude and Claude Code as a tap-through story: API token value, hours, streaks, tools, badges, a lev
> L121: - **Nothing, until you choose a link-sharing action.** All parsing and analysis run on your machine: the scan in
> L153: |Claude Code daily totals|`~/.claude/stats-cache.json`|messages, sessions and tool calls per day|

## 星数曲线

```mermaid
xychart-beta
    title "DogukanK/wrapped-for-claude 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `31983a06c11a` · [字段定义](../../DATASET.md)*
