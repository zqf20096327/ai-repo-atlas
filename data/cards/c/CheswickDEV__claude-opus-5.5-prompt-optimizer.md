# CheswickDEV/claude-opus-5.5-prompt-optimizer

⭐ 3 · Python · MIT · 推送 2026-10-20 · [GitHub](https://github.com/CheswickDEV/claude-opus-5.5-prompt-optimizer) · 个人维护

**面向 Claude Opus 5.5 用户的提示词优化 skill：生成带出处规则引用的最终 prompt**

以 Claude Code skill、claude.ai Project 与 API 脚本三种形式交付的提示词优化工具：用户提交原始 prompt 后进行 100 分评分与反模式扫描，最多提出三个补全问题，再按 S/M/L/XL 路由生成分级 prompt 与 API 参数（effort/max_tokens/streaming）。54 条规则均标注 Anthropic 官方文档出处，62 条 held-out prompt 上以盲评、隐藏编码测试等机器检查报告胜率。注释与说明随用户语言输出；宣称会多耗 token 而非节省。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 条规则均溯源至 Anthropic 官方文档，每处修改附规则引用
- 评分→提问→路由（S/M/L/XL）→22 点质量门的两轮优化流程
- 62 条 held-out prompt 上报告盲评胜率与隐藏编码测试结果
- 以 Claude Code skill、claude.ai Project、API Python 脚本三种方式使用，无需 API key（skill 路径）

## 适用场景

- 把写给旧模型的 prompt 迁移到 Opus 5.5 并修正参数习惯
- 为编码 agent 与无人值守流水线生成带 effort/max_tokens 预设的 prompt
- 粘贴长文档前按 <pasted_content> 规范整理输入

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14:  Claude Code skill · claude.ai Project · Claude API · Any prompt language · No API key needed
> L70: ./tools/sync_skill.sh        # installs ~/.claude/skills/prompt-opus55 (needs bash and python3)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `22791cadb34d` · [字段定义](../../DATASET.md)*
