# TobiasMue91/tobiasmue91.github.io

⭐ 59 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/TobiasMue91/tobiasmue91.github.io) · [官网](https://www.gptgames.dev/) · 个人维护

**面向浏览器用户：120+ 款 HTML 游戏与 210+ 款工具合集，几乎全部由 LLM 编写**

一个纯静态的浏览器游戏与工具合集：120 款游戏、210 款工具，页面为单文件 HTML/CSS/JS，无框架、无构建步骤，约 99.3% 代码由 ChatGPT 与 Claude 编写。少数工具通过 Cloudflare Worker 代理调用语言模型（页面不含 API key），多人联机与存档部分数据存于 Firebase/Firestore。开发流程基于 Claude Code 与 CLAUDE.md 约定，配合 util/ 脚本完成条目注册与站点检查，经 GitHub Pages 发布。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120 款游戏与 210 款工具，每页单文件自包含、无构建步骤
- 约 99.3% 代码由 AI 编写（ChatGPT/Claude），LLM 调用经 Cloudflare Worker 代理
- Claude Code 开发工作流：CLAUDE.md 约定 + 分支 PR 合并即发布
- 配套 util/ 脚本完成条目注册、列表生成与站点一致性检查

## 适用场景

- 在浏览器直接玩游戏或使用客户端小工具
- 了解用 LLM 批量生成网页游戏/工具的工作流与 prompt 示例
- 以本项目为基础开发自己的网页小游戏合集

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Over 120 browser games and 210 browser tools, almost all of them written by language models.
> L20: A few dozen tools call a language model through a Cloudflare Worker proxy, so no API key ever sits in a page.
> L24: The early entries were copy-pasted out of a chat window. These days most work runs through

## 星数曲线

```mermaid
xychart-beta
    title "TobiasMue91/tobiasmue91.github.io 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-13", "2026-12-24"]
    y-axis "stars" 57 --> 60
    line [59, 58, 59, 59]
```

2026-11-25 59 → 2026-12-24 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ca298052e219` · [字段定义](../../DATASET.md)*
