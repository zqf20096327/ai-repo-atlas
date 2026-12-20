# Vedantgitbot/booth

⭐ 35 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**为 LLM 应用提供结构化输出检查点的 Python 库**

零依赖的 Python 检查点层，插在 LLM 响应与应用下一步动作之间，返回结构化 BoothResult（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED）。提供同步 check()、异步 acheck() 与基于自备比较器的 check_with_evidence()，覆盖解析、歧义、置信度阈值（默认 0.7）与证据一致性检查，支持自定义输出指令后缀与 provider 原生响应解析。模型调用由应用自持，库本身不接入任何 provider。MIT 许可，经 PyPI 安装，README 明确说明结果不构成事实正确性保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种检查点 API：check()、check_with_evidence()、acheck()，输出结构化状态码
- 证据一致性检查由应用提供比较器（关键词匹配或 NLI 模型）
- 零依赖、provider 无关，模型调用函数由应用传入
- 支持自定义输出后缀与 provider 原生响应格式的 parse_fn

## 适用场景

- 拦截 LLM 应用中低置信、歧义或解析失败的输出
- 用证据比较器阻止与文档相矛盾的回答
- 本地小模型场景下区分模型调用失败与检查不通过

## 场景标签

 · 领域:LLM 基础设施/可靠性

## 证据(README 行号)

> L36: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L225: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 34, 33, 34, 36, 34, 35, 36, 35, 35]
```

2026-11-21 31 → 2026-12-20 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b49bc6e5f7db` · [字段定义](../../DATASET.md)*
