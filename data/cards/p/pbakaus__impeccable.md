# pbakaus/impeccable

⭐ 125,119 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**为编码 agent 提供设计词汇与审查命令的工具包**

以技能（skills）形式安装进各类编码 agent 的设计工具集：提供 24 个斜杠命令，覆盖风格调整（bolder/quieter/polish 等）、UX 评审（critique 打分）、技术审计（audit 按可访问性/性能/主题/响应式分 P0-P3 级）、活体迭代（live 在浏览器内选定元素并换变体）等。含 62 条确定性反套版式（slop）检测规则，无需 LLM 与 API key，可在 agent 钩子、CI/终端 CLI、Chrome 扩展三种方式运行，CLI 支持 SARIF 上传 GitHub code scanning。通过 npx 安装，支持约 20 种编码工具，也可 git submodule 或手动复制。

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

- 24 个斜杠命令，覆盖 steer/review/finish/iterate/plan 五类
- 62 条确定性 slop 检测规则，无 LLM、无 API key
- 三种检测运行方式：agent 钩子、CI/终端 CLI、Chrome 扩展
- live 模式在浏览器中选元素换变体并回写源码，支持 Vite/Next/SvelteKit/Astro/Nuxt

## 适用场景

- 让编码 agent 生成的界面避免套用默认灰紫渐变风格
- 在 CI 中对页面做可访问性与设计规则检查并拦截 PR
- 对现有组件做 UX 打分与修复优先级排序
- 团队通过 git submodule 固定版本共享设计规范

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 107940 --> 126680
    line [109501, 110097, 110650, 111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119]
```

2026-11-13 109,501 → 2026-12-12 125,119（+15,618）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `31a092c6ad7c` · [字段定义](../../DATASET.md)*
