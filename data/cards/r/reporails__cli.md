# reporails/cli

⭐ 141 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/reporails/cli) · [官网](https://reporails.com/) · 组织维护

**AI 编码代理指令文件的诊断 CLI：120+ 规则打分**

面向编码代理（Claude Code、Codex、Copilot、Cursor、Antigravity）的指令系统诊断工具：对项目中的代理指令文件按 120+ 规则（核心包+各代理专属包）进行检查，输出单一 Quality 分数与发现项。提供 xray 子命令读取 Claude Code 会话转录以展示上下文窗口占用。通过 npx/uvx 免安装运行，install 命令将插件装入 Claude Code 与 Codex，提供 GitHub Action 在 CI 中按分数阈值拦截回归。Free/Pro 分层：免费档每小时 5-100 次检查，Pro 解锁自动修复与跨文件重复定位。许可证为 BUSL 1.1，每版发布三年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 120+ 规则、六个规则包（核心+各代理专属）的指令诊断
- xray 从 Claude Code 本地转录重建上下文窗口占用视图
- GitHub Action 支持 strict 与 min-score 阈值拦截
- ails install 将插件装入 Claude Code 与 Codex

## 适用场景

- 在 PR 中检查代理指令质量回归，像 lint 一样拦截
- 分析 Claude Code 会话上下文窗口随时间的占用
- 为多代理团队统一检查并修复指令文件

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3: > **AI Instruction Diagnostics for coding agents. Validates the entire agentic instruction system against 120+ rules
> L46: Puts `ails` on your PATH, installs the reporails plugin into Claude Code and Codex when they are on your machine, a

## 星数曲线

```mermaid
xychart-beta
    title "reporails/cli 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 115 --> 144
    line [117, 120, 126, 127, 128, 129, 131, 132, 134, 136, 137, 138, 139, 140, 141, 142, 141, 141]
```

2026-11-19 117 → 2026-12-18 141（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b32f4c06d7fe` · [字段定义](../../DATASET.md)*
