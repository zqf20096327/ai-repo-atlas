# Romzhou/hero_quant

⭐ 19 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Romzhou/hero_quant) · 个人维护 · 中文 README

**单机部署的自然语言量化投研 Agent：行情到回测报告**

hero-quant 是面向量化研究者的 Agent 服务：输入一句自然语言，自动执行行情获取、时点（PIT）校验、回测与报告产出（positions.csv/metrics.json/tearsheet.html 等），并保留数据来源与工具调用审计记录。后端 FastAPI + LangChain，前端 React 19，支持 SSE 流式问答；依赖缺失、模型降级时在响应中显式标注 degraded。支持 Docker Compose 单机部署，MIT 许可。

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

- 一句话完成取行情→PIT 校验→回测→报告的投研闭环
- 每次工具调用进审计与 trace，哈希链治理账本可校验
- 降级场景（无密钥/无数据库）显式标记 degraded，不返回假结果
- 18 个注册工具覆盖行情、回测、指标与相关性

## 适用场景

- 用自然语言对 A 股/美股标的快速跑回测
- 需要每条结论可追溯数据来源与工具调用的投研流程
- 单机部署一套带审计与限流的量化研究问答服务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L16: hero-quant 是一个单机可部署的量化投研 Agent。输入一句自然语言，例如「600519.SH 近一月等权回测」，系统会自动获取行情、做时点（PIT）校验、执行回测，并产出 `positions.csv` / `fill
> L30: |投研闭环|一句话完成「取行情 → PIT 校验 → 回测 → 产出报告 + 证据账本」|

## 星数曲线

```mermaid
xychart-beta
    title "Romzhou/hero_quant 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-11-29 20 → 2026-12-23 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `32f9f8fab5c5` · [字段定义](../../DATASET.md)*
