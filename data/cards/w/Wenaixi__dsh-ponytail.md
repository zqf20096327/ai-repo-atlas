# Wenaixi/dsh-ponytail

⭐ 68 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Wenaixi/dsh-ponytail) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-ponytail) · 个人维护 · 中文 README

**DSH 插件：将 ponytail 懒人 senior 模式移植到 DeepSeek Harness**

将上游 DietrichGebert/ponytail 的「懒惰 senior 开发」理念移植到 DeepSeek Harness（DSH）的插件：通过 system prompt 注入七级（7-rung ladder）编码强度阶梯，提供 6 个技能（核心模式、反过度工程 code review、全仓复杂度审计、技术债清单、精简指标面板、帮助卡），不注册任何工具。采用 Zero Cache Miss 架构，强度切换通过回合末追加系统通知实现，保持历史 KV/Prompt Cache 不变；技能描述双语切换、6 个技能独立开关、headless 场景回退到 config.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个技能：懒人模式、反过度工程 review、全仓审计、技术债清单、指标面板、帮助卡
- Zero Cache Miss 架构：强度切换不破坏历史 KV/Prompt Cache
- 技能描述中英双语可配置，6 技能独立开关
- 纯 dsh.bundle 分发，零工具注册，HMR 热重载

## 适用场景

- 在 DSH 中约束 AI 编码行为，减少样板代码与过度工程
- 对整个仓库做可删代码复杂度审计
- 维护长会话场景下不失效的 prompt 缓存配置

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L14: A DeepSeek Harness (DSH) port of DietrichGebert/ponytail, maintained independently (ADR-0010). Injects the 7-rung l
> L24: Needs the DSH runtime (`npm i -g @deepseek-ai/dsh`). Node and pnpm floors are in the badges above. Examples use the

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-ponytail 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 47 --> 71
    line [49, 50, 51, 52, 54, 55, 56, 57, 58, 60, 62, 63, 65, 69, 68]
```

2026-11-18 49 → 2026-12-17 68（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `37f7c498d099` · [字段定义](../../DATASET.md)*
