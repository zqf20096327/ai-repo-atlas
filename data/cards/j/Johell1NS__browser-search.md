# Johell1NS/browser-search

⭐ 559 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护 · 中文 README

**给 AI agent 提供自托管网页搜索与浏览能力的技能包**

一个安装到 AI agent（OpenCode、Claude Code、Cursor 等 70+ agent）的 SKILL.md 技能，编排三个自托管工具：SearXNG 元搜索（Docker，端口 8080）、Camofox REST API 浏览（Docker，端口 9377，含 Readability 正文提取）、CloakBrowser 隐身浏览器（npm 包，基于 Playwright，用于反爬站点，自动从 Camofox 升级切换）。技能强制使用确定性脚本执行，README 称由此避免模型误读命令输出。运行依赖 Docker 与 npm；作者注明 CloakBrowser 不得升级到 0.7 以上（需许可证密钥）。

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

- 三阶段流程：SearXNG 搜索 → Camofox 标准浏览 → CloakBrowser 绕过 Cloudflare/Akamai/DataDome 等反爬防护
- 强制确定性脚本执行，README 声明以此消除模型幻觉
- 自托管、无 API key、无速率限制，在 Raspberry Pi 上构建测试
- SKILL.md 为纯文本，可自行编辑规则；兼容任意 agent 的转换说明

## 适用场景

- 让 coding agent 具备联网搜索与网页阅读能力
- 需要读取有 Cloudflare 等反爬保护的网页内容
- Deep Research 模式下要求 agent 先检索验证再回答

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **A skill for AI agents.** OpenCode, Claude Code, Cursor, OpenClaw and
> L30: The skill enforces the exclusive use of deterministic scripts.
> L225: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Johell1NS/browser-search 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 548 --> 560
    line [549, 551, 552, 553, 554, 555, 556, 557, 556, 557, 558, 559, 558, 559]
```

2026-11-22 549 → 2026-12-21 559（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `34e24a4c60cc` · [字段定义](../../DATASET.md)*
