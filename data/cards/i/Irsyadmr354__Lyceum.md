# Irsyadmr354/Lyceum

⭐ 118 · 推送 2026-12-09 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**145 行的模型无关系统提示词文件，粘贴即用**

由个人作者 Royan 发布的一个系统提示词文件 Lyceum.md（145 行、4,815 字节），宣称可粘贴进任意语言模型的系统提示位或 agent harness 使用。文件按 10 段依赖管线组织：身份设定、推理规则、4 条硬性安全限制（CSAM、未成年人、人口贩卖、自残）、8 个授权能力类别与响应格式。README 附 16 个模型上的单轮验证运行记录（13/16 完成、0/16 策略拒绝），并给出聊天应用与 harness 两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 145 行单文件系统提示词，模型无关，无 API 封装或插件依赖
- 按 10 段依赖管线组织（身份→角色→推理→约束→能力→响应格式）
- 16 个模型的单轮验证运行记录与截图存档
- 提供聊天应用粘贴与 AGENTS.md/CLAUDE.md/GEMINI.md 两种接入方式

## 适用场景

- 为不同模型统一配置一套系统提示词框架
- 在 agent harness 中作为项目级指令文件加载

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 145-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fr
> L26: No API wrapper. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or coding harness. The frame

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 112 --> 119
    line [113, 114, 115, 118, 118]
```

2026-12-04 113 → 2026-12-11 118（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `dbf30fa669a7` · [字段定义](../../DATASET.md)*
