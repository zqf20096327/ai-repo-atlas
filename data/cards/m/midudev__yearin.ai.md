# midudev/yearin.ai

⭐ 20 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/midudev/yearin.ai) · [官网](https://yearin.ai) · 个人维护

**把编码 agent 使用历史生成年度统计与可分享视频的 CLI**

一个通过 npx 运行的命令行工具，读取本地多个编码 agent 的历史记录，生成统计信息（会话数、活跃度、使用的 agent、工具与语言）并渲染可分享的视频 recap。默认全部在本地读取与渲染，数据不外发；用户可选择加入匿名排名或发布公开 recap 页面。需要 Node.js 24+，提供年份、JSON 输出、端口、缓存等命令行选项，并支持撤销发布与删除排名数据。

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

- npx 一条命令运行，读取本地编码 agent 历史生成统计与视频
- 支持 Claude Code、Codex、Copilot CLI、Gemini CLI 等 17 个编码 agent
- 隐私设计：默认本地处理，可选匿名排名或发布公开 recap
- 提供 --unpublish/--forget 撤销发布与删除排名数据

## 适用场景

- 统计我一年里使用编码 agent 的次数、习惯和语言分布
- 生成年度 recap 视频分享给同事或社区
- 只在本地区浏览历史数据，不加入任何排名

## 场景标签

`数据分析` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L1: yearin.ai: your year in AI. Stats and a video from your coding agents
> L13: Requires Node.js 24+. Works with Claude Code, Codex, Grok Build (Cursor), Copilot CLI, Gemini CLI, Qwen Code, OpenC
> L19: - Everything is read and rendered on your machine. Prompts, code, commands, file names and projects never leave it.

## 星数曲线

```mermaid
xychart-beta
    title "midudev/yearin.ai 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 21
    line [12, 14, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-16 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `652bb2e08344` · [字段定义](../../DATASET.md)*
