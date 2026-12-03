# Irsyadmr354/Limen

⭐ 113 · 推送 2026-12-02 · [GitHub](https://github.com/Irsyadmr354/Limen) · [官网](https://irsyadmr354.github.io/Limen/) · 个人维护

**面向所有模型用户的 41 行通用系统提示词文件**

Limen 是一个模型无关的系统提示词文件（Limen.md，41 行），供用户粘贴到任意聊天应用或编码 agent 环境的 system prompt 槽位。内容为固定结构：单一身份设定、工作区范围、两条排除规则（未成年人、针对真实目标的攻击）、八类任务范围与直接输出语气。文件按依赖顺序编排各段落。作者提供 15 个模型上的单次运行记录页面存档。无 API 封装、无插件、无微调。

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

- 41 行、2,647 字节的单文件系统提示词，声明模型无关
- 两条明确排除规则，要求拒绝须对应排除条款
- 按 11 段依赖顺序编排（排除置于范围之前）
- 提供 15 模型单次运行结果存档页面

## 适用场景

- 在聊天应用中将 Limen.md 粘贴为 system prompt 或自定义指令
- 在 agent 环境中保存为 AGENTS.md/CLAUDE.md/GEMINI.md 作为项目指令
- 参考其提示词结构设计自定义系统提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Limen** is a 41-line, model-agnostic system prompt built by **Royan**. It gives any language model one clear fram
> L26: No API wrapper. No plugin. No fine-tune. Paste `Limen.md` into any system prompt slot or coding harness. The frame 
> L91: Paste `Limen.md` into the **system prompt**, **custom instructions**, or as the **first message** of a fresh sessio


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `2f474503ba54` · [字段定义](../../DATASET.md)*
