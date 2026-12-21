# oekazuma/svelte-vitals

⭐ 25 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/oekazuma/svelte-vitals) · [官网](https://oekazuma.github.io/svelte-vitals/) · 个人维护

**给 SvelteKit 项目的发布前静态代码体检 CLI**

对 SvelteKit 应用做静态分析的 CLI 工具，无需浏览器，从 SEO、Performance、Correctness、Security、Architecture、Accessibility 六个维度独立打分并汇总为加权 Health 分数。提供多种 reporter（console/json/agent/sarif/github/md/html），其中 agent reporter 输出可供 AI agent 直接执行的 Markdown 修复文档；支持 GitHub Actions 内联 PR 标注与 SARIF 上传、vite dev 期间的实时仪表盘。当前处于 Pre-1.0，API、规则 ID、评分与输出格式可能随时破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六维度独立评分并汇总为加权 Health 分数
- agent reporter 输出可供 AI agent 直接执行的修复文档，在 Claude Code 等 harness 中自动选择
- GitHub 集成：零配置 PR 内联标注与 SARIF 上传，ci install 脚手架生成 Actions 工作流
- 为 Claude Code/Cursor/Codex 提供三个 slash-command 技能

## 适用场景

- 在 CI 中对每个 PR 运行静态检查并以退出码做门禁
- 让 AI agent 根据 agent reporter 的修复文档改进项目
- 开发期间在实时仪表盘查看全项目体检覆盖情况

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8:  Your SvelteKit app's code health, checked before it ships. Statically, no browser.
> L26: - Multiple reporters: `console`, `json`, `agent` (a Markdown remediation document an AI agent can act on directly),
> L31: - Agent Skills: `/setup-svelte-vitals`, `/improve-svelte`, and `/svelte-vitals` slash-command skills for Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "oekazuma/svelte-vitals 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-21 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `703c821e2db8` · [字段定义](../../DATASET.md)*
