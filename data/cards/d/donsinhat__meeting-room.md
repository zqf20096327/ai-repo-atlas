# donsinhat/meeting-room

⭐ 8 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/donsinhat/meeting-room) · 个人维护

**把 Claude Code、Codex、Gemini 聚在一室同答、讨论并投票的 Windows 应用**

免费 Windows 桌面应用，启动用户本机已登录的官方命令行工具（Claude Code、OpenAI Codex、Google Antigravity），将三者对同一问题的回答汇于一处；支持各先独立作答、轮流回复、多轮讨论以及带理由的（可匿名）投票，可 @ 定向提问，并可让各参与者经受控浏览器分别搜索网页。可链接项目文件夹，参与者每次编辑需用户逐条批准后保存。会议记录与提案可导出 Markdown/PDF，并可通过用户自己的 Tailscale 网络从手机继续。无自有账号、服务器与遥测，数据存本地 SQLite。计费走各工具用户自身的订阅计划，每个问题消耗对应计划额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 同题并发获取 Claude Code、Codex、Antigravity 三方回答，支持多轮讨论与带理由投票
- 以只读/沙箱方式启动各 CLI（Codex 只读沙箱、无 shell；Claude Code 去除自带工具与钩子），项目编辑逐条审批
- 网页搜索经 Playwright 分浏览器执行，搜索词走 Parallel 或 Exa
- 本地 SQLite 存储会议，导出 Markdown/PDF，Tailscale 手机接入

## 适用场景

- 同一问题同时听取三个模型的回答并让它们互相讨论、投票定论
- 让多个 CLI 代理只读浏览我的项目文件夹，编辑需我逐条批准
- 通过手机在 Tailscale 网络上继续电脑上的会议
- 导出会议纪要与提案为 Markdown 或 PDF 存档

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Meeting Room is a free Windows app that starts the official command line tools you already have, Claude Code, OpenAI
> L86: The page in `web/client` is plain JavaScript that `web/build.cjs` puts into one HTML file, and the program embeds i

## 星数曲线

```mermaid
xychart-beta
    title "donsinhat/meeting-room 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-28 8 → 2026-12-31 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `91a45a9bc56d` · [字段定义](../../DATASET.md)*
