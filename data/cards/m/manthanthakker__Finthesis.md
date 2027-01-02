# manthanthakker/Finthesis

⭐ 101 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/manthanthakker/Finthesis) · 个人维护

**面向金融研究的 agent 可接入 GenAI 研究框架**

Finthesis 提供一个将数据、特征、模型、策略与评估器以可插拔组件方式接入同一研究引擎的框架，用于回测、预测、假设验证与结果比对。所有入口（CLI、Python SDK、notebook、MCP、只读 dashboard）共享同一套类型化研究规范与不可变证据工件。框架不托管 LLM、不下单、不连券商，默认示例全部基于合成数据；自带 Persistence/HistoricalMean 等参考模型，Chronos 等重型适配器为可选依赖。目前处于开发阶段，未正式发布包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI、SDK、notebook、MCP 与只读 dashboard 共享同一研究引擎与证据工件
- 组件化生态：数据/特征/任务/模型/策略/评估器六类脚手架可单独贡献
- 通过 MCP 接入外部 agent，操作员审批控制执行权限
- 研究证据带时间戳分离、冻结假设与保留负结果的可复现机制

## 适用场景

- 让本地 agent 通过 MCP 发现并提交经审批的离线金融研究实验
- 在同一框架下对比移动平均策略与买入持有策略并评估费用与回撤
- 用冻结假设与时间序列切分验证特征对预测模型的增益
- 以贡献者模板向组件生态添加数据集、模型或评估器

## 场景标签

`金融量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An agent-native GenAI framework for financial research. Bring your own agents, data, models, strategies and evalua
> L115: The central design principle is **contribute once, use the same research engine everywhere**. The engine is indepe
> L159: Finthesis does not require us to host an LLM. Bring your own MCP-compatible agent, API or local model. Your agent 

## 星数曲线

```mermaid
xychart-beta
    title "manthanthakker/Finthesis 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 100 --> 102
    line [101, 101]
```

2027-01-01 101 → 2027-01-02 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7a5b348f00ac` · [字段定义](../../DATASET.md)*
