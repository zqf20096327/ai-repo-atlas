# luttje/mermaid-gpt

⭐ 18 · Svelte · MIT · 推送 2026-12-07 · [GitHub](https://github.com/luttje/mermaid-gpt) · [官网](https://luttje.github.io/mermaid-gpt/) · 个人维护

**用自然语言描述生成 Mermaid ER 图与类图的网页工具**

一个基于 Svelte/JavaScript 的网页应用：用户输入自然语言描述，通过 OpenAI GPT-3（text-davinci-003）生成 Mermaid 格式的类图或实体关系图。使用方式为在线 demo，用户需自备 OpenAI API key，key 仅存于浏览器 LocalStorage、不发送到别处；也可克隆仓库在本地运行。README 提供源码级安装步骤（npm install、npm run dev），提示词可在源码 prompts 文件夹查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言输入生成 Mermaid 类图与 ER 图
- 使用 OpenAI GPT-3 text-davinci-003 模型
- API key 仅存浏览器 LocalStorage
- 提供在线 demo 与本地源码运行两种方式

## 适用场景

- 输入数据库描述快速生成 ER 图
- 根据类结构描述生成 Mermaid 类图
- 在本地运行以避免在网页输入 API key

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Generates mermaid Class and Entity Relationship Diagrams based on your description, using GPT-3 (`text-davinci-003`)
> L5: To use it head over to the 💻 MermaidGPT demo, enter your OpenAI API key and start generating diagrams.

## 星数曲线

```mermaid
xychart-beta
    title "luttje/mermaid-gpt 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9cfdc65acea3` · [字段定义](../../DATASET.md)*
