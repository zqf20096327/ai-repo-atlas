# Irsyadmr354/Lyceum

⭐ 122 · 推送 2026-12-17 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**统一系统提示词文件：让任意 LLM 按同一框架回答**

由 Royan 构建的 211 行 model-agnostic 系统提示词文件 Lyceum.md，为语言模型提供统一指令框架：一个身份（Lumen）、四条硬边界加五条操作安全规则、八个授权能力域与响应格式说明，章节按依赖顺序组织成 8 阶段流水线。使用方式为将文件粘贴进聊天应用的 system prompt/custom instructions，或保存为 AGENTS.md/CLAUDE.md/GEMINI.md 供 agent harness 读取。README 附带 16 模型的单次请求验证记录与实测经验笔记。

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

- 单一 211 行提示词文件，声明可在任意模型会话中使用
- 四条硬边界与五条操作安全规则的指令层级设计
- 8 个能力域按类别而非工具清单组织
- 16 模型同一提示词的验证记录（13/16 完成）

## 适用场景

- 为不同聊天模型粘贴同一份系统提示词
- 在 agent harness 中以项目指令文件形式加载
- 研究系统提示词的章节组织与指令层级写法

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Lyceum** is a 211-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fr
> L26: No API wrapper. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or coding harness. The frame

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 112 --> 119
    line [113, 114, 115, 118, 118]
```

2026-12-04 113 → 2026-12-17 118（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cbae75f9189e` · [字段定义](../../DATASET.md)*
