# SLAI-wanxiang-automl/Wanxiang

⭐ 16 · Python · NOASSERTION · 推送 2026-11-05 · [GitHub](https://github.com/SLAI-wanxiang-automl/Wanxiang) · [官网](https://github.com/SLAI-wanxiang-automl/Wanxiang) · 组织维护 · 中文 README

**新能源出力预测 Agent：Harness 与 Agentic Workflow 双路线**

面向新能源场站出力预测任务，提供两个独立 Python 包：energy-tsf 走 Harness 路线，由外部宿主 Agent 通过 SKILL 契约与确定性 CLI 驱动，数值决策全部由代码完成，支持长期预测、滚动回测、受控发布与审计落盘；energy-expert 走 Agentic Workflow 路线，库内编排 LLM 工具调用与流水线，覆盖统计/ML/深度学习/Prophet/sktime/基础模型的宽模型谱系，支持 Ray/Dask/Spark 分布式与多窗口滚动评测，LLM 只负责意图理解与生成实验报告。自带 PVOD 光伏场站数据，要求 Python 3.10–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双包独立安装：energy-tsf 依赖轻（pandas/sklearn/lightgbm/xgboost），energy-expert 依赖较重（torch 等）
- LLM 不参与数值决策，排行榜与发布由指标和门禁决定
- Harness 路线提供配置哈希、输入指纹与分轨权限的可追溯执行
- energy-expert 支持多窗口滚动评测与三种集成方式，自带 PVOD 光伏数据

## 适用场景

- 对光伏/风电场站做长期运行的出力预测与滚动回测
- 在多条时序模型间做横向评测并生成实验报告
- 把预测能力接入 Codex/Claude Code 等外部宿主 Agent
- 需要可复现、可审计的预测发布流程时使用 Harness 路线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: **明月·万象** 用**两条并行技术路线**探索同一个问题：如何让 Agent 真正承担新能源场站的出力预测。
> L131: - 🧩 **新能源场景的数据协议**：统一目标 `y`、历史协变量 `H`、未来已知协变量 `F`；未来协变量必须是预测时点可获得的预报，不能用事后实测冒充。
> L133: - 🤖 **LLM 不参与数值决策**：只负责意图理解与结果解释，排行榜与发布由指标和门禁决定。

## 星数曲线

```mermaid
xychart-beta
    title "SLAI-wanxiang-automl/Wanxiang 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-17", "2026-12-22"]
    y-axis "stars" 11 --> 17
    line [12, 14, 15, 16, 16]
```

2026-12-03 12 → 2026-12-22 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `513410615945` · [字段定义](../../DATASET.md)*
