# hawerjamon/ai-character

⭐ 274 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hawerjamon/ai-character) · [官网](https://hawerjamon.github.io/ai-character/) · 个人维护

**为角色扮演 agent 设计角色卡并导出提示词的 CLI 工具**

AI Character 是一个角色卡构建工具包：提供角色卡 schema 与校验器，根据名称、特质、语气、场景生成角色提示词与背景故事，并支持导出 JSON 格式的角色卡。通过 git clone 源码加 pip 安装依赖运行，以 python -m 方式调用 CLI。README 明确说明该工具本身不调用 LLM，仅产出卡片与提示词，供角色扮演/陪伴类 agent 使用，并声明仅用于教育目的。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色卡 schema 与校验器
- 提示词与背景故事生成
- 导出 JSON 格式角色卡
- 提供在线卡片预览与校验页面

## 适用场景

- 为角色扮演 agent 设计结构化角色卡
- 生成可直接使用的角色扮演提示词
- 校验并导出 JSON 角色卡供其他 agent 消费

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  AI character toolkit: build character cards (name, traits, voice, scenario) and export prompts for roleplay agents.
> L13: - Character card schema + validator
> L39: **Does it call an LLM?** — No — it builds cards and prompts.

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/ai-character 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 300
    line [11, 175, 176, 274]
```

2026-12-21 11 → 2026-12-26 274（+263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8cf28bfe0ffd` · [字段定义](../../DATASET.md)*
