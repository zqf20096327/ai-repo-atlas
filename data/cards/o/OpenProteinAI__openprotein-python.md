# OpenProteinAI/openprotein-python

⭐ 17 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/OpenProteinAI/openprotein-python) · [官网](https://openprotein.ai) · 组织维护

**访问 OpenProtein.AI 蛋白质分析与建模 API 的 Python 客户端库**

openprotein-python 是 OpenProtein.AI REST API 的 Python 接口库，用于蛋白质分析与建模任务。用户凭登录凭据建立会话后，通过 Future 对象异步提交与跟踪任务、按日期/类型/状态/名称过滤与恢复历史作业；PoET 接口支持基于蛋白家族序列集构建 prompt、序列打分、单位点变异打分与序列采样生成。安装方式为 pip 或 conda，要求 Python 3.10 以上，计算由远端后端执行，需 OpenProtein.AI 账号凭据。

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

- PoET 模型序列打分、单位点变异打分与条件序列生成
- Future 对象异步任务跟踪与结果获取
- 作业列表过滤、按 ID 恢复与命名管理
- pip 与 conda 两种安装途径

## 适用场景

- 对蛋白家族序列做条件化打分与变异效应评估
- 从 prompt 采样生成新的蛋白序列
- 远程提交并跟踪蛋白质建模作业

## 场景标签

 · 领域:计算生物学/蛋白质建模

## 证据(README 行号)

> L6: The OpenProtein.AI Python Interface provides a user-friendly library to interact with the OpenProtein.AI REST API, e
> L39: session = openprotein.connect(USERNAME, PASSWORD)
> L91: ## PoET interface

## 星数曲线

```mermaid
xychart-beta
    title "OpenProteinAI/openprotein-python 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `36f2334def27` · [字段定义](../../DATASET.md)*
