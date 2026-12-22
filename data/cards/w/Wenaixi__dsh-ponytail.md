# Wenaixi/dsh-ponytail

⭐ 71 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wenaixi/dsh-ponytail) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-ponytail) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的防过度工程提示注入插件**

将上游 DietrichGebert/ponytail 的 7 阶梯反过度工程方法论移植为 DSH 插件：向系统提示注入“先删减、忌炫技、少建文件”的编码约束，提供 6 个技能（代码审查、仓库复杂度审计、技术债清单、指标看板等）。采用零缓存破坏架构，模式切换通过轮末增量通知实现，保持历史 KV/Prompt 缓存不变。技能描述支持中英双语切换，各技能可独立开关，注册零工具。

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

- 7 阶梯反过度工程方法论注入系统提示，含 full/lite/off 等强度档位
- 零缓存破坏架构：SystemPrompt 基线字节级静态，切换经轮末通知生效
- 6 个技能覆盖审查/审计/债务/指标，支持双语描述与独立开关
- 通过 ctx.configForms 与 ctx.remote 双官方通道读写配置，支持无 UI 降级

## 适用场景

- 让 AI 编码助手按 YAGNI 原则克制地产出代码
- 对仓库做过度工程审计并按可删减收益排序
- 长对话中频繁切换插件强度而不破坏提示缓存

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L14: A DeepSeek Harness (DSH) port of DietrichGebert/ponytail, maintained independently (ADR-0010). Injects the 7-rung l
> L24: Needs the DSH runtime (`npm i -g @deepseek-ai/dsh`). Node and pnpm floors are in the badges above. Examples use the

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-ponytail 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 48 --> 73
    line [50, 51, 52, 54, 55, 56, 57, 58, 60, 62, 63, 65, 69, 68, 69, 70, 71]
```

2026-11-23 50 → 2026-12-22 71（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ddc4a8c4e575` · [字段定义](../../DATASET.md)*
