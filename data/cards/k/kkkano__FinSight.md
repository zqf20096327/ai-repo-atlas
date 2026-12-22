# kkkano/FinSight

⭐ 66 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kkkano/FinSight) · 个人维护 · 中文 README

**面向投资者与开发者的证据可溯源 AI 金融研究平台**

以证据优先机制组织 AI 金融研究：单一原生 tool-calling 研究运行时协调主研究员与 7 个专家角色，所有引用、财务表格与图表绑定持久化的原始数据记录（RunData）并带整数引用编号；量化计算派发至隔离 Docker Python 容器，正式报告经只读事实校验（限 4 轮/90 秒）并保留版本化修订；另提供公开 US20 五日预测账本。技术栈为 FastAPI、React 19、PostgreSQL 16。明示不做组合管理、选股、回测与自动交易。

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

- 原生 tool-calling 循环 + 7 个声明式专家角色，支持一级并行委派
- 图表/表格直接绑定真实数据句柄，量化计算在隔离容器中运行
- 只读事实校验器与整数内联引用，修订保留版本历史
- 公开 US20 预测账本按冻结评估协议记录每次预测结果

## 适用场景

- 查询个股行情、财报与新闻并要求每条结论可溯源
- 在隔离沙箱中运行确定性金融量化计算
- 查阅公开预测账本核验历史预测准确度

## 场景标签

`多智能体` `RAG` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L26: **FinSight AI** takes a strict evidence-first approach: a single **native tool-calling research runtime** (`backend
> L60: - **Native Multi-Role Research Runtime** — One native tool-calling loop (`backend/agent_runtime/loop.py`) shared by
> L5: **Evidence-Backed AI Financial Research Platform**

## 星数曲线

```mermaid
xychart-beta
    title "kkkano/FinSight 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-17", "2026-12-22"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-23 63 → 2026-12-22 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `45d7ad37d519` · [字段定义](../../DATASET.md)*
