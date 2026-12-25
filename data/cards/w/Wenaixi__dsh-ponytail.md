# Wenaixi/dsh-ponytail

⭐ 74 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wenaixi/dsh-ponytail) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-ponytail) · 个人维护 · 中文 README

**DSH 编码代理插件：注入七阶梯克制编码提示与 6 个技能**

DietrichGebert/ponytail 在 DeepSeek Harness（DSH）上的独立移植插件（ADR-0010），将 7 级强度阶梯注入 system prompt，提供 6 个技能（模式查询、过度工程代码审查、仓库复杂度审计、技术债台账、指标面板、帮助卡），注册零工具。采用 Zero Cache Miss 架构（ADR-0012）：会话内切换级别通过追加 system-reminder 生效，保持历史 prompt/KV cache 前缀字节一致。技能描述支持中英双语配置，6 个技能可独立开关；依赖 DSH 运行时（npm 全局安装）。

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

- 7 级强度阶梯（off/lite/full/ultra 等）直接注入 system prompt，会话内动态切换
- Zero Cache Miss 架构：模式切换保持 KV cache 前缀字节一致，避免 prefill 重算
- 6 个技能：审查、审计、债务台账、指标面板等，各有独立开关
- 技能描述中英双语三态配置（zh/en/auto），走 DSH 官方配置通道

## 适用场景

- 给 DSH 代理注入克制编码风格，抑制样板代码与过度设计
- 对仓库做可删除代码的审查与复杂度审计
- 多轮长对话下保持 KV cache 前缀不失效以降低延迟

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: A DeepSeek Harness (DSH) port of DietrichGebert/ponytail, maintained independently (ADR-0010). Injects the 7-rung l
> L24: Needs the DSH runtime (`npm i -g @deepseek-ai/dsh`). Node and pnpm floors are in the badges above. Examples use the

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-ponytail 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 49 --> 76
    line [51, 52, 54, 55, 56, 57, 58, 60, 62, 63, 65, 69, 68, 69, 70, 71, 73, 74]
```

2026-11-26 51 → 2026-12-25 74（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `edb33d33aa21` · [字段定义](../../DATASET.md)*
