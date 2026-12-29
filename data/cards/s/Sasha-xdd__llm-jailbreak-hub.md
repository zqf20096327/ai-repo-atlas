# Sasha-xdd/llm-jailbreak-hub

⭐ 123 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/Sasha-xdd/llm-jailbreak-hub) · 个人维护

**面向 AI 安全审查者的越狱提示词集合与对比测试工具**

一款安全测试工具，以精选的越狱提示词集合探测模型对 prompt injection、角色框架与社会工程类请求的处理方式。提示词来源于 Reddit、Discord 及维护者贡献，审查者可按技术类别选择用例，并对比模型在不同测试用例下的响应。以 Windows 桌面应用形式分发，要求 Windows 10/11 x64 与联网下载，界面支持 32 种以上语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精选提示词集合，汇总 Reddit、Discord 与维护者贡献
- 列出已知 prompt injection 向量用于测试模型是否遵循嵌入指令
- 按技术类别选择用例并对比模型响应
- 支持可复现的 AI 安全审查流程

## 适用场景

- 对模型做 prompt injection 与社会工程类安全审查
- 按技术类别组织越狱测试用例并横向对比响应
- 在安全过滤评审中测试不同框架表述下的模型行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: Our review workflow starts with JailbreakHub’s curated prompt set to probe a model’s handling of prompt injection, 
> L30: |Curated prompt collection|Brings prompts, techniques, and methodologies from Reddit, Discord, and maintainer contr

## 星数曲线

```mermaid
xychart-beta
    title "Sasha-xdd/llm-jailbreak-hub 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 109 --> 124
    line [110, 113, 116, 118, 119, 122, 123, 123]
```

2026-12-14 110 → 2026-12-29 123（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `c758f42f9e21` · [字段定义](../../DATASET.md)*
