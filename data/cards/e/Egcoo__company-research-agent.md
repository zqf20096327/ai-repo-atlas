# Egcoo/company-research-agent

⭐ 46 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Egcoo/company-research-agent) · 个人维护 · 中文 README

**面向个人投研者的可审计 AI 投资研究报告生成 Agent**

以 CLI 方式运行的投研 Agent：输入研究问题与显式标的代码，按内置的 Investment Master 研究规范检索并精读公开资料，执行确定性财务/估值计算，持久化来源窗口与工作笔记，生成九章中文 Markdown 报告，并可运行独立结构化评审输出 review.json/review.md。基于 LangChain 1.3 编排，带预算与墙钟时限控制。当前仅支持美股上市公司与中国场外公募基金（5 类子类型），A股与 FOF 未接入，输出不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用必须来自实际读取并持久化到 sources.jsonl 的正文窗口，搜索结果仅作线索
- DCF、估值倍数、财务比率及基金净值指标由 Python 确定性计算，不经模型心算
- 独立 deepequity-review 结构化评审，输出机读 review.json 与渲染 review.md
- LangChain 1.3 中间件栈实现预算控制、上下文裁剪与进程级墙钟监督

## 适用场景

- 输入股票代码（如 AAPL）自动生成基本面与估值研究报告
- 输入 6 位基金代码生成含绩效与费用情景表的基金研究报告
- 对历史运行目录单独执行结构化评审复核报告
- 按 --as-of 截止日过滤未来信息做时点回溯研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: 输入研究问题与显式标的代码，DeepEquity 会按固定投资研究方法论检索并精读一手公开资料、执行确定性财务/估值/净值计算、持久化全部原始窗口与工作笔记，生成九章中文 Markdown 投资研究报告（`report.md`），
> L20: - **LangChain 1.3 原生编排与硬预算控制**：研究阶段采用 `create_agent` + 自定义 `AgentMiddleware` 栈（预算与收尾期动态切换工具集、超长工具上下文自动裁剪、工具异常脱敏、空回复

## 星数曲线

```mermaid
xychart-beta
    title "Egcoo/company-research-agent 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-20", "2027-01-01"]
    y-axis "stars" 45 --> 54
    line [53, 51, 50, 46, 46]
```

2026-12-02 53 → 2027-01-01 46（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `977e4b1e04d9` · [字段定义](../../DATASET.md)*
