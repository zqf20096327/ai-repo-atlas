# TobiasMue91/tobiasmue91.github.io

⭐ 58 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/TobiasMue91/tobiasmue91.github.io) · [官网](https://www.gptgames.dev/) · 个人维护

**面向玩家的纯前端浏览器游戏与工具集，绝大多数由 LLM 编写**

一个收录约 130 款浏览器游戏和 220 多个浏览器工具的静态站点，全部为单文件 HTML/CSS/JS，无框架无构建。据 README 声明约 99.3% 代码由语言模型编写，早期用 ChatGPT，现主要用 Claude Code 在仓库工作流中开发（分支、PR、合并即发布到 GitHub Pages）。站点自身无追踪无 cookie；约二十多个页面通过 Cloudflare Worker 代理调用语言模型，密钥不落页面。MIT 许可，npx http-server 即可本地运行。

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

- 约 130 款游戏与 220+ 工具，每页为单一自包含 HTML 文件
- 工作流基于 Claude Code：CLAUDE.md 约束、IDEAS.md 积压、PR 合并即发布
- AI 页面经 Cloudflare Worker 代理调用语言模型，页面不含 API key
- 无分析、无追踪、无自有 cookie，本地存档与设置留在浏览器

## 适用场景

- 直接在浏览器里玩单文件小游戏或使用小工具
- 参考用 LLM 协作开发游戏的工作流与提示词存档
- 本地起服务浏览或二次修改这套游戏源码

## 场景标签

 · 领域:游戏/网页工具集

## 证据(README 行号)

> L3: Some 130 browser games and over 220 browser tools, almost all of them written by language models.
> L39: - **AI pages:** about two dozen games and tools send what you type to a language model, through a Cloudflare

## 星数曲线

```mermaid
xychart-beta
    title "TobiasMue91/tobiasmue91.github.io 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-30", "2027-01-01"]
    y-axis "stars" 57 --> 60
    line [59, 58, 59, 58, 58]
```

2026-12-03 59 → 2027-01-01 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d0cd3c9d1477` · [字段定义](../../DATASET.md)*
