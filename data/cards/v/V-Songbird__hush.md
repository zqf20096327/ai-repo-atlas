# V-Songbird/hush

⭐ 54 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/V-Songbird/hush) · [官网](https://github.com/V-Songbird/foundry) · 个人维护

**Claude Code 插件：把长回复折叠为一份可扫读的简短答案**

面向 Claude Code 的附加插件：在用户设定的长度档位（minimal/standard/explainer，经 /hush:config 配置）内输出单条结构化答案，含加粗结论、精确到文件与行的链接、阻塞项与 Next: 步骤；中间步骤折叠与噪声日志裁剪仅在 Claude Desktop 中运行，且不隐藏错误。安装需 Claude Code 2.1.323+ 与本地 Node.js 22+，通过 /plugin marketplace 两条命令装入。README 另附 180 个任务的对照测试结果与成本数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种长度预设，经 /hush:config 以自然语言自定义
- 答案内嵌精确到 auth.js:58 形式的文件行链接
- 会话级暂停/恢复（hush off / hush on）
- README 附 180 任务对照基准与盲测可读性数据

## 适用场景

- 让 Claude Code 修 bug 后只看结论、改动位置和下一步
- 长会话中减少刷屏与 token 消耗
- 按需切换 minimal/explainer 档位控制信息量

## 场景标签

 · 领域:开发者工具/AI 编程助手插件

## 证据(README 行号)

> L10:  Hush works in Claude Code only.
> L16: Hush is an add-on for Claude Code, the AI assistant that writes code for you. Long replies turn into walls of text 
> L18: Prompts ask for brief answers, but rarely stick. Hush delivers one scannable answer at your chosen length: bold res

## 星数曲线

```mermaid
xychart-beta
    title "V-Songbird/hush 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-07 54 → 2026-12-07 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e208b8acfa99` · [字段定义](../../DATASET.md)*
