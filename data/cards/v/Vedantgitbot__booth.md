# Vedantgitbot/booth

⭐ 36 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**给 LLM 应用加输出检查点的 Python 库：拒绝不可靠输出**

零依赖的 Python 检查点层，插入在模型响应与应用下一步动作之间：booth.check() 包装应用已有的模型调用函数，对输出做解析、歧义、置信度与自定义校验检查，返回结构化 BoothResult（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED）供应用决定放行或拒绝；check_with_evidence() 用调用方提供的比较器核验答案与证据的一致性，本身不调用 LLM。支持同步与异步 API、provider 无关、自定义输出指令与重试次数。库自身不做事实正确性保证，可靠性取决于比较器选择。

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

- 三个 API：check()（同步）、acheck()（异步）、check_with_evidence()（证据比对，不调用 LLM）
- 五种结构化状态码（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED）与诊断字段
- 零依赖、provider 无关：由应用提供模型调用函数
- 自定义 suffix 替换输出指令，为推理类任务留出思考空间

## 适用场景

- 拦截编造回答：按政策文档证据核验模型答案后再放行
- 在生产流水线中区分解析失败、低置信度与调用失败的原因
- 本地小模型上验证自报置信度的可靠性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L36: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L161: |`booth.check()`|Synchronous|Evaluates model responses for parsing, ambiguity, confidence, and an optional custom 
> L225: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 25 --> 37
    line [26, 27, 28, 29, 30, 31, 32, 33, 34, 33, 34, 36, 36]
```

2026-11-08 26 → 2026-12-08 36（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f744b3c99293` · [字段定义](../../DATASET.md)*
