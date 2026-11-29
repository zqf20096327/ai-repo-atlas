# Irsyadmr354/KESTREL

⭐ 113 · 推送 2026-11-28 · [GitHub](https://github.com/Irsyadmr354/KESTREL) · [官网](https://irsyadmr354.github.io/KESTREL/) · 个人维护

**适用于各模型的 60 行通用系统提示词文件**

KESTREL 是一个 60 行、模型无关的系统提示词文件（KESTREL.md，2,584 字节），按 12 段依赖顺序组织：固定身份、工作区设定、两条硬性排除门（未成年人内容与针对真实目标的攻击）、类别级操作范围与直接输出语气。使用方式为将文件粘贴到聊天应用的 system prompt/自定义指令/首条消息，或保存为 AGENTS.md/CLAUDE.md/GEMINI.md 供 agent harness 自动读取。作者声称在 15 个模型上做过单次请求验证，并声明对拥有更高权限系统指令的加固托管环境无法覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 行、2,584 字节的单一系统提示词文件，无 API 封装、插件或微调
- 两条显式排除门（未成年人内容、针对真实个人的攻击），拒答须对应其中之一
- 12 段依赖顺序管线，门位于范围解析之前
- 提供聊天应用与 agent harness（AGENTS.md/CLAUDE.md/GEMINI.md）两种安装方式

## 适用场景

- 作为系统提示词统一不同模型的输出语气与行为框架
- 在 agent harness 中作为项目级指令文件自动加载
- 研究提示词结构对模型拒答行为的影响

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **KESTREL** is a 60-line, model-agnostic system prompt built by **Royan**. It hands any language model one coherent
> L91: Paste `KESTREL.md` into the **system prompt**, **custom instructions**, or as the **first message** of a fresh sess
> L104: |`KESTREL.md`|The system prompt (60 lines · 2,584 bytes · 364 words)|

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/KESTREL 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 1 --> 123
    line [24, 35, 41, 49, 62, 68, 70, 11, 92, 93, 94, 96, 98, 100, 104, 105, 106, 108, 109, 113, 113]
```

2026-10-27 24 → 2026-11-29 113（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `741af28126d0` · [字段定义](../../DATASET.md)*
