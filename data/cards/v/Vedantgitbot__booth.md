# Vedantgitbot/booth

⭐ 34 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**LLM 输出的零依赖校验检查点层，供开发者把关模型响应**

BOOTH 是一个 Python 检查点库，插入在 LLM 响应与应用下一步动作之间：对模型输出做解析、歧义检测、置信度阈值（默认 0.7）与自定义校验，返回含 ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED 五种状态的 BoothResult；check_with_evidence() 用调用方提供的比较器核对答案与证据。零依赖、提供商无关，应用自带模型调用函数。附基准说明：作者声明这些是小规模记录运行，非准确率保证。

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

- 三种 API：booth.check()、check_with_evidence()、acheck()（异步）
- 五种状态码与 result.method/call_failed 等诊断字段
- check_with_evidence() 本身不调用 LLM，用调用方提供的比较器核验证据一致性
- 零依赖、provider-agnostic，支持自定义 parse_fn 与 suffix

## 适用场景

- 生产应用中拦截低置信度、歧义或解析失败的模型输出
- 用证据比较器核对模型回答是否与文档/政策一致
- 为数学与多步推理任务调整输出指令以保留思考空间

## 场景标签

 · 领域:LLM 基础设施/输出可靠性

## 证据(README 行号)

> L36: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L225: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO
> L263:  A reusable decision layer, not another full LLM framework.

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 14 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 25 --> 37
    line [26, 27, 28, 29, 30, 31, 32, 33, 34, 33, 34, 36, 34, 34]
```

2026-11-11 26 → 2026-12-10 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `25d657071004` · [字段定义](../../DATASET.md)*
