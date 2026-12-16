# pbakaus/impeccable

⭐ 127,035 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**为编码 agent 提供设计词汇与检查技能，减少 AI 生成界面的套路化输出**

以 agent 技能形式安装到编码工具中的设计工作流集合：24 个斜杠命令分为 Steer（bolder/quieter/typeset 等方向调整）、Review（critique 评分 UX、audit 技术审计）与 Finish（polish/harden/adapt 等收尾）三类；内置 63 条确定性规则的 slop 检测器，无 LLM、无 API key，可在 agent hook、CI/CLI、浏览器扩展三种方式运行。通过 npx 安装，支持 Claude Code、Codex CLI、GitHub Copilot 等 20 余种编码工具，也可用 git submodule 或手动复制分发；无 Node 时引擎以自包含二进制运行。主要面向已有界面组件的迭代打磨。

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

- 24 个斜杠命令覆盖设计方向调整、UX 评审与上线收尾
- 63 条确定性规则的 slop 检测器，无需 LLM 与 API key
- 支持 agent hook、CI/CLI（含 GitHub code scanning SARIF 上传）、浏览器扩展三种运行方式
- 支持 20 余种编码工具，提供 npm、submodule、手动复制多种安装路径

## 适用场景

- 让编码 agent 生成页面时避免千篇一律的默认样式
- 在 CI 中对 UI 文件做可访问性与质量检查并在 PR 上标注
- 在浏览器中选中元素实时切换设计变体并写回源码
- 对已有组件做上线前的 polish 与 edge case 加固

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d75a286b4b3b` · [字段定义](../../DATASET.md)*
