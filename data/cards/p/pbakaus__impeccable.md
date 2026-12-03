# pbakaus/impeccable

⭐ 120,636 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**给编码 Agent 的设计词汇与审查命令集，拦截 AI slop**

以 Agent 技能形式安装到 Claude Code、Cursor、Codex CLI 等编码工具，提供 24 个斜杠命令：polish/bolder 等用于引导生成方向，critique/audit 用于设计审查与可访问性检查；内置 62 条确定性规则的设计检测器，无需 LLM 与 API key，可在 Agent 钩子、CI（SARIF/GitHub code scanning）或 Chrome 扩展中运行。通过 npx 安装，也支持插件市场、git submodule 与手动复制；检测引擎为自包含二进制，Node 仅 npx 需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个斜杠命令覆盖引导、审查、收尾、迭代与规划
- 62 条确定性 slop 检测规则，无需 LLM 与 API key
- CLI 支持 SARIF 上传 GitHub code scanning 与 PR 新增告警门禁
- Live 模式在浏览器选中元素并热替换变体写回源码

## 适用场景

- 让编码 Agent 生成的界面摆脱千篇一律的默认风格
- 在 CI 中对 UI 变更做设计质量与可访问性门禁
- 用 critique/audit 对现有页面打分并按优先级修复

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The design vocabulary for your coding agent. Steer with `polish` and `bolder`, review with `critique` and `audit`, a
> L29: - **A slop detector.** 62 deterministic rules flag the tells above, plus quality problems like cramped padding and 
> L13: Works with Claude Code, Cursor, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, Grok Build, OpenCode, G

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 89415 --> 123474
    line [92253, 94976, 96794, 98005, 99126, 106050, 107498, 108216, 108912, 109501, 110097, 110650, 111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636]
```

2026-10-29 92,253 → 2026-12-03 120,636（+28,383）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `52aded998a7c` · [字段定义](../../DATASET.md)*
