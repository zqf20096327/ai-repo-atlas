# xorbitsai/xrouter-llm

⭐ 42 · Python · NOASSERTION · 推送 2026-10-26 · [GitHub](https://github.com/xorbitsai/xrouter-llm) · 组织维护 · 中文 README

**LLM 路由决策服务：预测哪个模型能完成请求并选最便宜者**

xrouter-llm 是一个 prompt 感知的 LLM 路由决策服务：输入提示词后预测哪些模型能完成该请求，再选出成本最低的合格模型，并记录每次决策——它不实际调用底层 LLM。基于 IRT 风格的因式分解模型，用模型公开基准分建模能力轴、用嵌入训练的 Ridge 回归建模提示难度轴，通过 HTTP API 与单页 UI 提供服务，决策日志写入 SQLite。以 pip 包发布，内置训练好的路由器与 41 个模型档案；支持接入 Xinference 嵌入后端、自训模型替换与 YAML 模型注册表扩展。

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

- 预测模型完成概率并选择成本最低的合格模型，决策记录到 SQLite
- IRT 因式分解：capability(model)×difficulty(prompt) 两轴解耦建模
- 内置 41 个模型能力档案的 YAML 注册表，添加模型即添加文件
- wheel 内置训练好的路由器，安装后可开箱即用

## 适用场景

- 为多模型接入的应用自动选择每条请求成本最低的合格模型
- 通过 API 为 Agent 系统提供路由决策并留存历史记录
- 在自有流量上重训难度模型以覆盖编码/终端之外的任务类型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: `xrouter-llm` is a prompt-aware LLM **routing-decision** service: it predicts
> L14: It answers "which model should serve this prompt?" and records the choice — it
> L15: does NOT call the underlying LLMs.

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/xrouter-llm 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 39 --> 43
    line [42, 40, 42, 42]
```

2026-11-02 42 → 2026-12-05 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `91a1d97c3e50` · [字段定义](../../DATASET.md)*
