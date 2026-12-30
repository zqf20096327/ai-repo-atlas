# iw4p/partialjson

⭐ 106 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/iw4p/partialjson) · 个人维护

**LLM 流式输出不完整 JSON 的 Python 解析修复库**

Python 库，用 3 行代码解析部分或未完成的 JSON：已到达的文本即刻返回，无法判定是否完整的转义或代理对暂不输出；支持 strict=False 保留原始转义文本、JSON5 语法（注释、单引号、无引号键）以及 on_extra_token 回调处理值后的多余文本。通过 pip 从 PyPI 安装，描述中注明常见用途是解析 ChatGPT、OpenAI 等 LLM 的流式 JSON 响应。带 pytest 测试，含与 1.1.0 版本行为对照的兼容性测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析流式到达的不完整 JSON，已完成部分即刻返回
- strict=False 模式保留含反斜杠的原始文本
- 支持 JSON5（注释、无引号键、单引号）
- on_extra_token 回调与 last_parse_reminding 处理多余文本

## 适用场景

- 解析 LLM 流式响应中尚未闭合的 JSON
- 在 JSON5 格式数据流上做增量解析
- 处理 JSON 值后附带多余文本的输入

## 场景标签

 · 领域:开发工具/JSON 解析

## 证据(README 行号)

> L5: ## Parse Partial and incomplete JSON in python
> L49: The optional `json5` dependency speeds up parsing of complete JSON5 documents: `pip install partialjson[json5]`. Pa

## 星数曲线

```mermaid
xychart-beta
    title "iw4p/partialjson 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-27", "2026-12-30"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 106]
```

2026-12-01 104 → 2026-12-30 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c7b161ff74ad` · [字段定义](../../DATASET.md)*
