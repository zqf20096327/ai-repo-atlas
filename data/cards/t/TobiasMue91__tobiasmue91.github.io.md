# TobiasMue91/tobiasmue91.github.io

⭐ 59 · HTML · MIT · 推送 2026-12-26 · [GitHub](https://github.com/TobiasMue91/tobiasmue91.github.io) · [官网](https://www.gptgames.dev/) · 个人维护

**AI 生成的浏览器小游戏与工具合集（约130游戏/220工具）**

托管约 130 个浏览器游戏与 220 余个浏览器工具的集合站点，几乎全部由语言模型编写，页面为单文件 HTML/CSS/JS，无框架、无构建步骤，多数逻辑在浏览器本地运行。约两打页面会通过 Cloudflare Worker 代理把用户输入发送给语言模型，联机对战与计划存储使用 Firebase。开发流程通过 Claude Code 在独立分支上进行，以 PR 合并到 main 触发 GitHub Pages 发布，MIT 许可发布。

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

- 约130个游戏与220+工具，页面为单文件自包含 HTML/CSS/JS
- 约两打游戏/工具通过 Cloudflare Worker 代理接入语言模型，页面不含 API key
- Claude Code 工作流：CLAUDE.md 约束 + IDEAS.md 积压 + 分支 PR 发布
- 无追踪、无自有 cookie，本地保存设置与进度；提供 util/ 脚本自动化注册新条目

## 适用场景

- 直接在浏览器玩无需安装的游戏
- 用摄像头计数做俯卧撑的体感小游戏
- 本地转换85+文件格式且不上传文件
- 参考其提示词示例与自定义 GPT 指南文档

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: Some 130 browser games and over 220 browser tools, almost all of them written by language models.
> L39: - **AI pages:** about two dozen games and tools send what you type to a language model, through a Cloudflare
> L46: The early entries were copy-pasted out of a chat window. These days most work runs through

## 星数曲线

```mermaid
xychart-beta
    title "TobiasMue91/tobiasmue91.github.io 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-13", "2026-12-26"]
    y-axis "stars" 57 --> 60
    line [59, 58, 59, 59]
```

2026-11-27 59 → 2026-12-26 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ff018e0aea2e` · [字段定义](../../DATASET.md)*
