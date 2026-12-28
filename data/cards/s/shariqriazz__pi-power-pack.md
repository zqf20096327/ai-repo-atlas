# shariqriazz/pi-power-pack

⭐ 16 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shariqriazz/pi-power-pack) · [官网](https://pi.dev/packages/pi-power-pack) · 个人维护

**为 Pi 编码代理提供子代理/后台终端/压缩等扩展套件**

面向 Pi coding agent 的扩展套件，包含子代理、后台 PTY 终端、六段式上下文压缩、目标与任务清单、结构化提问、图像/视频/音频理解、WebP 重编码、Firecrawl 网络搜索与网页抓取等 13 个扩展，可通过 `pi config` 逐个开关并通过 `/reload` 生效。通过 npm 或 GitHub 源安装，开发流程基于 mise 与 bun，MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个可独立开关的扩展，`pi config` 切换后 `/reload` 生效
- 子代理支持 profile、worktree 隔离、peer 消息与 /fusion 会话模式
- Smart Compaction 提供 prompt-cache 复用与 token/byte 阈值控制
- 工具名加作用域前缀（bg_*、*subagent*）避免与宿主工具冲突

## 适用场景

- 在 Pi 会话中并行运行多个后台代理与终端任务
- 长会话中按阈值压缩上下文并复用 prompt cache
- 让代理通过选择题形式向用户确认决策
- 为不支持 WebP 的模型回传 JPEG/PNG 图像

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Subagents, background terminals, smart compaction, goals, a task list, structured questions, image/video/audio under
> L15: pi install npm:pi-power-pack

## 星数曲线

```mermaid
xychart-beta
    title "shariqriazz/pi-power-pack 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-24", "2026-12-28"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 16, 17, 16, 16]
```

2026-11-29 15 → 2026-12-28 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `63af2ee08d04` · [字段定义](../../DATASET.md)*
