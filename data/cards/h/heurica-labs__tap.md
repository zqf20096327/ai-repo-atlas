# heurica-labs/tap

⭐ 6 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/heurica-labs/tap) · [官网](https://heurica.dev/tap) · 组织维护

**让任意聊天模型以纯文本格式进行工具调用的协议与解析库**

TAP（Text Action Protocol）定义一种纯文本工具调用协议：模型回复一句说明加一个 fenced JSON 块，宿主按序执行动作并回传观察结果，循环至 done。仓库提供协议规范（SPEC.md）、150 条一致性测试向量、JSON Schema，以及 TypeScript 与 Python 两个零运行时依赖的解析库，内置宽松解析规则处理模型输出的残缺 JSON（Python 字面量、尾逗号、缺失括号等）与模型自造观察的情况。面向需要为不支持原生工具调用 API 的模型（含小型、廉价、自托管模型）添加工具能力的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯文本协议：一个 JSON 块携带批量动作，宿主按序执行并在首个失败处停止
- 宽松解析与 JSON 修复：处理 Python 字面量、尾逗号、截断回复等 150 条一致性向量
- TypeScript/npm 与 Python/PyPI 双语言库，零运行时依赖，含观察格式化器、工具目录渲染器与小 agent 循环
- 不替代 MCP，可与 MCP 在宿主端共存使用

## 适用场景

- 为不支持原生 tool-calling API 的模型（小型/自托管）接入工具调用
- 希望一轮回复内批量执行多个动作以减少往返
- 实现跨语言协议端口时用一致性向量做自检

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The Text Action Protocol. Tool use for any model, in plain text.**
> L128: Both libraries also include an observation formatter, a tool catalog renderer, a ready-made briefing for the model
> L134: |`SPEC.md`|The protocol: reply format, execution rules, observations, lenient parsing, error feedback, the tool ca

## 星数曲线

```mermaid
xychart-beta
    title "heurica-labs/tap 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-11-30 4 → 2026-12-15 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `97625cffc897` · [字段定义](../../DATASET.md)*
