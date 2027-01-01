# Wenaixi/dsh-ponytail

⭐ 79 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Wenaixi/dsh-ponytail) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-ponytail) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的代码精简理念技能插件（6 技能）**

将上游 DietrichGebert/ponytail 的懒人 senior 模式与七阶梯子移植为 DeepSeek Harness（DSH）Cordis 插件：把阶梯规则注入 system prompt，提供 /ponytail、/ponytail-review、/ponytail-audit 等 7 个技能，注册零工具。核心机制为零缓存破坏架构——会话激活后 SystemPrompt 基线锁定，档位切换通过追加到当前用户消息的 system-reminder 生效，保持 KV cache 前缀字节一致。支持 off/lite/full/ultra 档位、每技能开关、双语技能描述，配置经官方 DSH 通道读写 profile 目录。依赖 DSH 运行时 0.4.x。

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

- 零缓存破坏架构：档位切换保持 prompt/KV cache 前缀字节一致
- 7 个技能：最小改动、变更质量评审、全仓审计、技术债台账、任务转 PR 等
- 技能描述双语切换（zh/en/auto），各技能可独立开关
- 配置面板含 3 层优先级诊断链与一键重置

## 适用场景

- 在 DSH 会话中约束代码改动风格，避免过度工程
- 对已有变更做质量评审与全仓审计
- 把任务直接转成带评审轮次的 GitHub PR
- 长对话场景下保持缓存命中、降低延迟

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: A DeepSeek Harness (DSH) port of DietrichGebert/ponytail, maintained independently (ADR-0010). Injects the 7-rung l
> L20: Features a **Zero Cache Miss Architecture** (ADR-0012): once a session is activated, its SystemPrompt baseline stay

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-ponytail 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 52 --> 81
    line [54, 55, 56, 57, 58, 60, 62, 63, 65, 69, 68, 69, 70, 71, 73, 74, 75, 76, 79, 79]
```

2026-12-03 54 → 2027-01-01 79（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `413d311ccc9e` · [字段定义](../../DATASET.md)*
