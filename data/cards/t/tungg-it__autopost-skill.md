# tungg-it/autopost-skill

⭐ 3 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tungg-it/autopost-skill) · 个人维护

**让 Claude Code/Codex 通过真实浏览器自动发帖到三大社交平台的技能集**

一组面向 Claude Code 与 Codex 的 agent skills，通过 Playwright MCP 驱动真实 Chrome/Brave（带持久化浏览器配置，保持登录态）向 Facebook Pages/Groups、TikTok、YouTube 发帖，无需社交平台 API key。提供一次撰写、按平台生成变体（遵循 Workspace 品牌语音：语气、禁用词、固定标签、行动号召）、发布前预览（dry run）与失败 Destination 重跑。安装脚本自动补齐 Node.js ≥20、ffmpeg、浏览器与 Playwright MCP，并向检测到的 agent 注册技能与 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Playwright MCP 驱动真实浏览器发帖，无需社交平台 API key
- 按 Workspace 品牌语音生成各平台变体文案
- dry run 预览与失败 Destination 的选择性重跑
- 支持添加新 agent（描述文件契约）与新 Platform（Playbook 数据文件）

## 适用场景

- 让 Claude Code/Codex 帮我一次撰写并同时发布到 Facebook、TikTok、YouTube
- 不用申请平台 API key，用已登录的浏览器配置自动发帖
- 发布前预览效果，失败的渠道单独重发

## 场景标签

`浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: Autopost is a set of **agent skills** for Claude Code and Codex that **auto-post** content to **Facebook**, **TikTok
> L41: - **Agents**: Claude Code (detected by the `claude` command, skills in `~/.claude/skills`) and Codex (detected by t

## 星数曲线

```mermaid
xychart-beta
    title "tungg-it/autopost-skill 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `c4c72a8aae74` · [字段定义](../../DATASET.md)*
