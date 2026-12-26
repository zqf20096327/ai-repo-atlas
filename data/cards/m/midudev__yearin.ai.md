# midudev/yearin.ai

⭐ 17 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/midudev/yearin.ai) · [官网](https://yearin.ai) · 个人维护

**CLI：把编程 agent 的使用历史生成年度统计与可分享视频**

通过 npx 运行的 Node.js CLI 工具，读取本地多种编程 agent（Claude Code、Codex、Gemini CLI、Copilot CLI 等 16 种）的会话记录，生成年度统计与可分享的视频回顾。默认全部在本机读取与渲染，仅在用户确认后才上传匿名排名或发布公开回顾页；提供 --share/--publish/--unpublish/--forget 等控制选项，以及 JSON 输出、年份选择、本地端口等参数。需要 Node.js 24+，并提示 Claude Code 的 30 天记录清理设置限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 16 种编程 agent 的本地历史记录生成年度统计与视频
- 默认全部本地处理，分享/发布均需用户显式确认
- 提供匿名排名、公开回顾页及 unpublish/forget 删除选项
- --json 输出统计 JSON，可保存为文件

## 适用场景

- 生成我的编程 agent 年度使用统计和分享视频
- 加入匿名世界排名而不暴露姓名
- 回顾一年内在各 agent 工具上的活动与语言分布

## 场景标签

 · 领域:开发工具/统计可视化

## 证据(README 行号)

> L7: **Your year in AI.** Stats and a shareable video from your coding agents' history.
> L13: Requires Node.js 24+. Works with Claude Code, Codex, Grok Build (Cursor), Copilot CLI, Gemini CLI, Qwen Code, OpenC

## 星数曲线

```mermaid
xychart-beta
    title "midudev/yearin.ai 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 18
    line [12, 14, 15, 16, 17, 17]
```

2026-12-16 12 → 2026-12-26 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `380dbdfb333d` · [字段定义](../../DATASET.md)*
