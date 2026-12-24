# Vedantgitbot/booth

⭐ 38 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**给 LLM 应用加输出可靠性检查点的 Python 库**

零依赖的 Python 库，在 LLM 响应与应用下一步动作之间插入检查点，返回结构化 BoothResult（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED）。提供 check()、check_with_evidence()、acheck() 三个 API：检查解析、歧义、自报置信度与自定义验证器，并可基于应用提供的证据做对比判断；不自行调用 LLM，模型访问由使用方传入。面向构建 LLM 应用的开发者，以 PyPI 包 boothpy 发布，MIT 许可。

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

- 零依赖、provider 无关：由应用提供模型调用函数
- check_with_evidence() 基于证据比较器校验答案，可拦截与文档矛盾的回答
- 结构化状态码与诊断字段（method/call_failed/attempts）区分失败原因
- 支持 parse_fn 适配 provider 原生返回格式与 suffix 自定义输出指令

## 适用场景

- 在生产应用中拦截低置信或无法解析的 LLM 输出
- RAG 场景下校验答案是否与检索到的政策/文档一致
- 本地模型（Ollama）输出质量检查与异步执行流接入

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L36: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L164: |`booth.check_with_evidence()`|Synchronous|Evaluates a supplied answer against application-provided evidence using
> L227: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 39
    line [31, 32, 33, 34, 33, 34, 36, 34, 35, 36, 35, 36, 38, 38]
```

2026-11-25 31 → 2026-12-24 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `912bd1f48372` · [字段定义](../../DATASET.md)*
