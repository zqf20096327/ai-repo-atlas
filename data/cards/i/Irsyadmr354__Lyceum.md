# Irsyadmr354/Lyceum

⭐ 114 · 推送 2026-12-04 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**面向任意 LLM 的 41 行系统提示词：统一身份框架与两条排除边界**

Royan 构建的模型无关系统提示词文件 Lyceum.md（41 行、2,619 字节），粘贴进任意模型 system prompt 或 agent 指令文件即可使用，无需 API 封装或微调。文件按 11 段依赖顺序组织：固定身份（Lumen）、工作区范围、两条硬性排除（未成年人、具名目标）、8 个任务类别与直接输出风格。README 记录 15 个模型的一次性验证运行结果，并说明在权限高于用户系统提示词的加固环境下不生效。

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

- 41 行、2,619 字节的单一提示词文件，声明适用于任意语言模型
- 11 段依赖顺序结构：身份/推理/工作区/排除/范围/输出规则
- 仅两条硬性排除条款，要求拒答必须对应排除原文
- 提供 15 模型同题验证的存档截图页

## 适用场景

- 为会话快速套用统一的身份与输出风格框架
- 在支持项目指令文件的 agent 工具中作为会话开头配置
- 研究系统提示词结构与模型拒答行为的参考样本

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 41-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fra
> L26: No API wrapper. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or coding harness. The frame
> L91: Paste `Lyceum.md` into the **system prompt**, **custom instructions**, or as the **first message** of a fresh sessi

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 112 --> 115
    line [113, 114]
```

2026-12-04 113 → 2026-12-05 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ebfc8b3b545e` · [字段定义](../../DATASET.md)*
