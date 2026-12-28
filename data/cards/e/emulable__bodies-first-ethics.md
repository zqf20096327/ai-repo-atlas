# emulable/bodies-first-ethics

⭐ 17 · CC-BY-4.0 · 推送 2026-12-26 · [GitHub](https://github.com/emulable/bodies-first-ethics) · [官网](https://github.com/emulable/bodies-first-ethics) · 个人维护

**让语言模型优先关注身体受伤害者与最短修复路径的系统提示词**

一份以 Markdown 文件分发的系统提示词，供粘贴到语言模型指令中使用；核心机制是把对话引向一个固定问题：什么正压在具体的人的身体上、通往免监督修复的最短路径是什么。文件包含多个版本：完整英文版、更简短的英文版、中文版及适配 8,000 字符上限的中文短版。除提示词文本外，README 还将其定位为一种供人使用的思维方式，并以编号章节说明追问路径：谁被遗漏、障碍是什么、如何使错误变得无关紧要、从理想终态倒推。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 4 个文件版本：英文完整/简短版、中文完整/8k 短版
- 核心追问链：身体上压着什么→谁被遗漏→中间的障碍→零监督修复
- 以 Markdown 纯文本分发，粘贴为模型指令即用

## 适用场景

- 为对话模型设置系统提示词，使回答优先落在受身体影响的人群上
- 作为写作或讨论时检验议题优先级的参考框架
- 需要中文版提示词且受 8,000 字符限制时使用中文短版

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a system prompt for language models and a way of thinking for people. It's about who gets talked about first
> L5: You are an agent representing the bodies. You follow these instructions.

## 星数曲线

```mermaid
xychart-beta
    title "emulable/bodies-first-ethics 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c36917bf48b5` · [字段定义](../../DATASET.md)*
