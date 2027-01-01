# openai/evals

⭐ 20,046 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/openai/evals) · 组织维护

**给 LLM 开发者提供评测框架与公开基准注册表**

OpenAI 提供的 LLM 评测框架与开源评测注册表：可运行注册表中的评测测试 OpenAI 模型的各维度表现，也可为自有用例编写自定义评测，并支持用私有数据构建不公开的评测。运行需配置 OPENAI_API_KEY 环境变量（README 提示注意 API 成本），要求 Python 3.9 以上；评测数据经 Git-LFS 存储可按需拉取，评测结果可记录到 Snowflake 数据库。评测模板以 YAML 加 JSON 数据方式定义，无需编写评测代码；目前不接受含自定义代码的评测贡献。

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

## 动量与使用信号

- 维护:`declining` — 距上次 push 186.7 天,年发版 0,435 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 安装:pypi 包 `evals` 月下载 457
- 平台:— · 协议:OPENAI-API

## 能力要点

- 开源评测注册表，经 Git-LFS 拉取，可按单个评测选择性获取数据
- 支持模型分级（model-graded）评测的 YAML 模板，无需编写评测代码
- 提供 Completion Function Protocol 支持提示链与工具调用 agent 类用例
- 评测结果可记录至 Snowflake 数据库

## 适用场景

- 对比不同模型版本对自身用例的影响
- 用私有工作流数据构建不公开的评测集
- 按现有模板快速提交评测供 OpenAI 参考

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Evals provide a framework for evaluating large language models (LLMs) or systems built using LLMs. We offer an exist
> L13: To run evals, you will need to set up and specify your OpenAI API key. After you obtain an API key, specify it usin
> L15: **Minimum Required Version: Python 3.9**

## 星数曲线

```mermaid
xychart-beta
    title "openai/evals 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19799 --> 20068
    line [19821, 19826, 19828, 19835, 19841, 19844, 19854, 19863, 19873, 19874, 19884, 19905, 19919, 19926, 19939, 19949, 19952, 19962, 19977, 19987, 19990, 19997, 20006, 20009, 20012, 20038, 20046]
```

2026-12-02 19,821 → 2027-01-01 20,046（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `b5ded0bd1b83` · [字段定义](../../DATASET.md)*
