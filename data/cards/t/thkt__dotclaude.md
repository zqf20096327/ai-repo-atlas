# thkt/dotclaude

⭐ 13 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/thkt/dotclaude) · 个人维护

**为 Claude Code 用户提供开箱即用的个人配置（技能/代理/钩子）**

以 dotfiles 形式分发的 Claude Code 个人配置仓库：clone 到 ~/.claude 即可使用，包含一个质疑设计方案的 AI 代理（critic-design）、输出样式定义与文档；部分规则、settings.json 与 hooks 位于同作者的 thkt/tack 仓库。可选安装沙箱运行时以限制文件系统与网络访问，另提供六个质量管道工具（lint/格式化/质量门等，可选安装，且未被 settings.json 自动接线）。用户输出语言默认日语、可配置。MIT 许可，支持 macOS/Linux。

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

- git clone 到 ~/.claude 即完成安装
- critic-design 代理用于挑战设计方案
- 可选沙箱运行时限制文件系统与网络访问
- 六个可选质量工具：guardrails/formatter/gates/assay/reviews/shields

## 适用场景

- 为新机器快速搭建一套 Claude Code 配置
- 在设计评审中引入质疑设计方案的 AI 代理
- 配合沙箱运行时约束 Claude Code 的命令执行权限

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: A comprehensive configuration system for Claude AI with custom commands,
> L14: The rules and skills (`/scoping`, `/implement`, `/sweep`, and others), `settings.json`, and the hooks it registers 

## 星数曲线

```mermaid
xychart-beta
    title "thkt/dotclaude 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2b0f58cfec92` · [字段定义](../../DATASET.md)*
