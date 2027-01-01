# EthanAlgoX/AIStock

⭐ 367 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/EthanAlgoX/AIStock) · 个人维护

**个人股票研究与持仓记录工作台，可接入本地或远程模型**

面向个人投资者的研究工作台：在本地记录持仓与交易流水、设置价格阈值提醒、核对券商对账单（FIFO 读取持仓快照）、生成个股研究报告与每日简报。基础功能无需模型 key；需要对比研究或提问时可在工作台中接入本地 Codex CLI（ChatGPT 订阅）、Ollama 本地模型或其他 provider API。技术栈为 Python 3.12 后端加 Node.js 前端，本地以 git clone 源码方式运行，另提供桌面应用与在线 demo；main 分支多处功能标注为 development preview，仅用于研究模拟交易。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持仓记录、对账核对与价格阈值提醒无需模型 key
- Research assistant 支持接入本地 Codex、Ollama 或其他 provider API
- Portfolio Snapshot 工具以 FIFO 读取持仓数据供模型查询
- 提供 Roundtable 模拟研究视角与第二模型复核机制

## 适用场景

- 记录并核对我的股票持仓与券商对账单
- 为关注个股生成研究报告并检查证据缺口
- 设置价格阈值提醒并在应用内收提醒

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **AI Stock** is a personal research workspace for following stocks you own or watch. Record trades and set price ale
> L111: Open **Research assistant**. Choose **Connect local Codex** for an existing ChatGPT subscription, or **Configure m
> L136: In **Workspace → Platform settings → Models & runtime**, configure a model with tool support, test the connection 

## 星数曲线

```mermaid
xychart-beta
    title "EthanAlgoX/AIStock 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2027-01-01"]
    y-axis "stars" 362 --> 368
    line [363, 365, 366, 367, 367]
```

2026-12-03 363 → 2027-01-01 367（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `018981300c3b` · [字段定义](../../DATASET.md)*
