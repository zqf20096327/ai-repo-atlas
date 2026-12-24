# pbakaus/impeccable

⭐ 130,543 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**给编码 agent 提供设计词汇与检查技能的工具**

Impeccable 以 agent 技能形式安装到 Claude Code、Codex CLI、GitHub Copilot 等编码工具中，提供 24 条设计命令：Steer 类命令调整界面风格（bolder/quieter/typeset 等），critique 与 audit 分别做 UX 评分与技术质量审计，并含 63 条确定性规则的 slop 检测器（无 LLM、无 API key），可在 agent 内、CI/终端 CLI（含 GitHub/GitLab 报告上传）与 Chrome 扩展三种方式运行。通过 npx 安装，也支持 git submodule、插件市场或手动复制。init 命令生成 PRODUCT.md 供后续命令读取。craft 命令已标记 deprecated。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条设计命令覆盖风格引导、评审与收尾打磨
- 63 条确定性 slop 检测规则，无 LLM、无 API key
- 检测器可在 agent 内、CI/终端与 Chrome 扩展三种环境运行
- live 模式在浏览器中选元素并热切换变体，支持 Vite/Next/SvelteKit 等

## 适用场景

- 让 AI 生成的网页界面符合明确的设计方向而非默认风格
- 在 CI 中对 UI 变更做设计/可访问性检查并在 PR 上标注
- 用 critique/audit 对现有页面组件做可用性与质量审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 114188 --> 131569
    line [115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119, 125535, 125849, 126215, 126728, 127035, 127683, 128077, 128443, 128809, 129249, 129686, 130121]
```

2026-11-25 115,636 → 2026-12-24 130,121（+14,485）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `576784eec267` · [字段定义](../../DATASET.md)*
