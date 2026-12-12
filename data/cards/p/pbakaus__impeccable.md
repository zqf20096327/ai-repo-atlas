# pbakaus/impeccable

⭐ 125,535 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**给编码 Agent 用的设计词汇与审查技能包，拦截 AI 糟粕**

安装到 Claude Code、Codex CLI、Gemini CLI 等编码 Agent 内的技能集：24 个斜杠命令按 steer/review/finish/iterate/plan 五组组织，可对页面或组件发出 bolder、critique、audit、harden 等指令。配套一个 62 条确定性规则的 slop 检测器（无 LLM、无 API key），可在 Agent 钩子、CLI/CI（含 SARIF 上传 GitHub code scanning）和 Chrome 扩展三种方式中运行。通过 npx 安装器、插件市场、git submodule 或手动复制分发。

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

- 24 个面向编码 Agent 的设计命令（steer/review/finish 等）
- 62 条确定性 slop 检测规则，无 LLM、无 API key
- 检测器可接入 CI，输出 SARIF 并上传 GitHub code scanning
- live 模式在浏览器中选中元素并热替换变体，写回源码

## 适用场景

- 让编码 Agent 生成的前端页面不落入千篇一律的模板样式
- 在 CI 中对 UI 目录做设计问题扫描并阻断新增问题
- 对已有页面按可用性启发式打分并按 P0-P3 排序修复项

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L31: - **A slop detector.** 62 deterministic rules flag the tells above, plus quality problems like cramped padding and 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3cd283b1fcb7` · [字段定义](../../DATASET.md)*
