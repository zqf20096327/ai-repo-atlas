# pbakaus/impeccable

⭐ 126,728 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**为编码 agent 提供设计词汇与审查命令，拦截 AI 风格化缺陷**

以 agent 技能形式安装到 Claude Code、Codex CLI、Gemini CLI 等 20 余种编码工具中的设计工具集：提供 24 个命令，分 Steer（bolder/quieter/typeset 等方向控制）、Review（critique 评分、audit 检查可访问性与性能）、Finish（polish/harden）等类。内置 63 条确定性规则的设计检测器，无需 LLM 与 API key，可在 agent hook、CI CLI（含 GitHub code scanning/SARIF 上传）与 Chrome 扩展三种方式中运行。需 Node 仅为支持 npx，检测引擎为独立二进制。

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

- 24 个斜杠命令覆盖设计方向控制、UX 评审与交付前打磨
- 63 条确定性设计规则检测器，无需 LLM 与 API key
- CLI 支持 --json/--sarif 输出与 GitHub code scanning 集成
- Live 模式在浏览器中选中元素并热替换变体回写源码

## 适用场景

- 让编码 agent 生成的前端页面避开模板化的默认设计
- 在 CI 中对 UI 目录或渲染页面跑设计检查并在 PR 上标注
- 团队通过 git submodule 固定版本共享同一套设计规则

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An
> L78: **In your agent.** The design hook scans every UI file your agent edits and hands the findings back before the agen

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 109815 --> 128265
    line [111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119, 125535, 125849, 126215, 126728]
```

2026-11-17 111,352 → 2026-12-16 126,728（+15,376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `52d5061144e6` · [字段定义](../../DATASET.md)*
