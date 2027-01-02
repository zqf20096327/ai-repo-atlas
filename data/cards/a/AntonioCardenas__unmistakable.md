# AntonioCardenas/unmistakable

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AntonioCardenas/unmistakable) · [官网](https://dev.to/turingsoracle/unmistakable-skill-offline-ai-ui-slop-scanner-design-system-1oai) · 个人维护

**给编码 agent 用的前端反模板化设计技能与扫描器**

面向编码 agent 的设计技能包：提供方向契约、图形语言清单、DESIGN.md 设计系统提取等规则，约束 agent 生成的 UI 避免常见默认样式；配套一个仅用 Python 标准库实现的 57 条确定性规则离线扫描器，读取 HTML/JSX/Vue/Svelte/CSS 等文件，输出 SARIF 并提供 GitHub Action 在 PR 中拦截。需 Python 3.8+，无网络与 API key。通过 skills CLI、Claude Code 插件或 git clone 安装到多个 agent 工具。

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

- 57 条确定性规则的离线扫描器，支持 SARIF 2.1.0 输出
- 兼容 Claude Code、Cursor、Codex CLI、Gemini CLI、GitHub Copilot 等 agent 工具
- /unmistakable system 从 URL、截图或代码提取品牌生成 token 文件、design-system.html 与 A4 品牌手册
- 提供可复用 GitHub Action 在 PR 中标注 diff 上的发现

## 适用场景

- 让编码 agent 生成符合统一设计语言的页面
- 在 CI 中扫描前端代码并拦截违规样式
- 从现有站点反向提取设计系统与品牌 token
- 为 AI 搜索与答案引擎优化页面的 SEO/GEO

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: A design skill for coding agents that bans the purple gradients, neon glows, glass cards, and 50/50 heroes every mod
> L13: Works with **Claude Code**, **Cursor**, **Codex CLI**, **Gemini CLI**, **GitHub Copilot**, **Windsurf**, **OpenCode
> L33: - **Proof, not adjectives.** 57 deterministic checks, an 18-gate ship checklist, SARIF output for GitHub code scann

## 星数曲线

```mermaid
xychart-beta
    title "AntonioCardenas/unmistakable 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 18
    line [5, 6, 7, 8, 9, 14, 15, 17, 17]
```

2026-12-04 5 → 2027-01-02 17（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4d624e4a875c` · [字段定义](../../DATASET.md)*
