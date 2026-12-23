# utkarshkgithub/compliance-planner

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/utkarshkgithub/compliance-planner) · 个人维护

**为印度算法交易场景生成带逐字引用的合规方案**

面向印度算法交易合规场景的检索增强系统：将 16 份 SEBI/NSE 监管文件建立检索索引，输入一个业务场景后，按理解、检索、起草、核验四步流水线输出三份清单——合规步骤、禁止事项与未决问题，每条均附文件名、页码与逐字引用。引用采用标签制并由代码解析回文档页码做字符串匹配核验，文件替代关系由人工核对的 manifest 数据决定检索范围。模型调用经统一网关做限流、重试、回退与成本上限。README 含 29 个场景的评测表与成本拆分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签制引用：模型只写标签，系统解析为文档与页码并做逐字匹配核验
- BM25 与嵌入检索融合，被替代文件不进入检索
- 统一模型网关：限流、重试、超时、回退与单请求成本上限
- 附 29 场景固定评测集与 commit 标记的评测报告

## 适用场景

- 判断某金融科技业务场景在 SEBI/NSE 规则下的合规步骤与边界
- 为合规回答快速定位生效版本的条款原文
- 查看规则文档之间替代/修订关系后的检索策略实现

## 场景标签

`RAG` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L7: Compliance Planner answers such a scenario with three lists:
> L19: Architecture: documents are ingested into a search index; a request goes through understand, retrieve, draft and ve

## 星数曲线

```mermaid
xychart-beta
    title "utkarshkgithub/compliance-planner 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `19fc2b0e4c55` · [字段定义](../../DATASET.md)*
