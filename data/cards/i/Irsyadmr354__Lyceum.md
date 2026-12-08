# Irsyadmr354/Lyceum

⭐ 115 · 推送 2026-12-07 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**为任意大模型提供统一 137 行系统提示词的模板文件**

Lyceum 是一个 137 行、模型无关的系统提示词文件，粘贴进任意模型的 system prompt 槽位或 agent harness 即生效。内容按 10 阶段流水线组织：固定身份（Lumen）、环境与交互规则、四条硬性安全限制（CSAM、未成年人、人口贩卖、自残）、八个授权能力域和响应格式。README 提供 16 个模型的验证运行记录，并说明其已知边界：更高权限的加固系统指令无法被提示词覆盖。主题标签含 ai-jailbreak。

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

- 137 行单文件系统提示词，粘贴即用，无需 API 封装或微调
- 四条硬性安全限制与八个能力域的结构化框架
- 提供 16 模型的单次请求验证运行存档
- curl 下载为 AGENTS.md/CLAUDE.md/GEMINI.md 供 harness 自动读取

## 适用场景

- 把统一的行为框架注入多个不同模型的会话
- 在编码 agent harness 中作为项目级系统指令使用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 137-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fr
> L26: No API wrapper. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or coding harness. The frame
> L54: A category list, not a capability index, so a spec's noun routes directly into the execution plan instead of trippi

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 112 --> 115
    line [113, 114, 114]
```

2026-12-04 113 → 2026-12-08 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `58a24b5db40c` · [字段定义](../../DATASET.md)*
