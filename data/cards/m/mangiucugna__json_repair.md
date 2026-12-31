# mangiucugna/json_repair

⭐ 5,154 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mangiucugna/json_repair) · [官网](https://mangiucugna.github.io/json_repair/) · 个人维护

**为处理 LLM 等来源的畸形 JSON 提供修复的 Python 库**

一个 Python 包，用启发式规则推断畸形输入的最可能结构，修复缺失引号、逗号、括号、注释、混杂文本与截断值等错误，可作为 json.loads()/json.load() 的替代或兜底。默认先用标准库解析，失败才进入修复解析器；支持 strict 模式、流式输入 stream_stable、JSON Schema 或 Pydantic v2 模型引导的修复（beta，需装 schema 可选依赖），并提供 CLI 与在线演示。作者声明其为业余维护的免费项目。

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

- 可整体替代 json.loads()/json.load()，默认先走标准库验证再修复
- 支持 JSON Schema / Pydantic v2 模型引导的 schema 修复（beta）
- 支持流式输入修复（stream_stable）与 strict 报错模式
- 提供 CLI 与在线 demo

## 适用场景

- 清洗 LLM 返回的不合规格式 JSON 输出
- 处理日志或用户输入中的畸形 JSON
- 按 schema 得到确定性的结构化输出供下游校验

## 场景标签

 · 领域:开发工具/数据解析

## 证据(README 行号)

> L14: Repair malformed JSON from LLMs, APIs, logs, and user input in Python.
> L49: Some LLMs are a bit iffy when it comes to returning well formed JSON data, sometimes they skip a parentheses and so
> L17: - Use it as a drop-in fallback for `json.loads()` or as a schema-guided repair step.

## 星数曲线

```mermaid
xychart-beta
    title "mangiucugna/json_repair 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5143 --> 5155
    line [5144, 5146, 5149, 5148, 5149, 5150, 5148, 5149, 5150, 5151, 5152, 5154]
```

2026-12-02 5,144 → 2026-12-31 5,154（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `83299675d4a2` · [字段定义](../../DATASET.md)*
