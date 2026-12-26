# VernonOY/replicalpha

⭐ 10 · JavaScript · MIT · 推送 2026-05-02 · [GitHub](https://github.com/VernonOY/replicalpha) · 个人维护 · 中文 README

**量化论文复现 Agent：PDF 生成因子代码、回测与可复现性评分**

面向量化研究者与个人投资者的 CLI 工具：输入研究论文 PDF，经 PDF→因子代码→回测→Red Team 校验→可复现性评分的流水线，输出结构化论文元数据、可执行 Python 因子代码、IC 时序、5 项 Red Team 检查结果与英文复现报告。附 Web 界面提供论文时间线、组合模拟、IC 衰减监控与可编辑 IDE 工作区；含 HTTP 服务端（uvicorn/FastAPI）。依赖 OpenAI API 做卡片抽取，另提供无需 API key 的离线演示路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令完成 PDF→因子代码→回测→Red Team→评分的复现流水线
- 5 项计算型 Red Team 检查（过拟合提示、数据泄漏、样本集中度等）
- 复现结果时间线视图与 IC 衰减告警监控
- HTTP 服务端暴露 POST /runs 与 GET /runs 接口

## 适用场景

- 验证已发表量化论文中的因子在近期数据上是否仍有效
- 把自己的市场数据接入 DataAdapter 协议复现论文
- 监控已复现因子的 IC 衰减并触发告警
- 无 PDF 时用自然语言从 arxiv/SSRN/Scholar 搜索待复现论文

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: > Research-reproduction Agent: PDF → factor code → backtest → Red Team Validator → reproducibility score.
> L121:     PDF[📄 Paper PDF] --> EXT[paper2alpha<br/>PyMuPDF + LLM]

## 星数曲线

```mermaid
xychart-beta
    title "VernonOY/replicalpha 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ea9fbca68ee8` · [字段定义](../../DATASET.md)*
