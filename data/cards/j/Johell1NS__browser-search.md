# Johell1NS/browser-search

⭐ 560 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护 · 中文 README

**给 AI agent 提供的联网搜索技能：搜索+浏览+绕过防护**

面向 AI agent 的技能（SKILL.md），封装三个自托管工具形成三阶段流程：SearXNG 元搜索引擎负责搜索（Docker, :8080，JSON 输出），Camofox 经 REST API 驱动 Firefox 浏览标准站点（Docker, :9377），CloakBrowser（基于 Playwright 的 Chromium）处理有反爬防护的站点，Camofox 被拦截时自动升级切换。通过强制使用确定性脚本，README 称可消除模型对命令与输出的误读。需 npm 安装依赖并启动 Docker 容器；锁定的 CloakBrowser 0.6 免许可证，0.7 起需要许可密钥。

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

- SearXNG 搜索 + Camofox 浏览 + CloakBrowser 绕过防护的三级流程
- Camofox 被反爬拦截时自动切换到 CloakBrowser
- SKILL.md 为纯文本，可自行编辑规则适配工作流
- 自托管运行，无需 API key，README 称可在 Raspberry Pi 上运行

## 适用场景

- 让 Claude Code/Cursor 等 agent 自主联网搜索并阅读网页
- 读取有 Cloudflare 等反爬防护的站点内容
- 为 deep research 类任务强制 agent 先检索核实再回答

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **A skill for AI agents.** OpenCode, Claude Code, Cursor, OpenClaw and
> L38: 1. **SearXNG** — metasearch engine for the search phase (multi-source, JSON)
> L232: npx skills add Johell1NS/browser-search

## 星数曲线

```mermaid
xychart-beta
    title "Johell1NS/browser-search 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 551 --> 561
    line [552, 553, 554, 555, 556, 557, 556, 557, 558, 559, 558, 559, 560, 560]
```

2026-11-26 552 → 2026-12-25 560（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6a6c7782bbc9` · [字段定义](../../DATASET.md)*
