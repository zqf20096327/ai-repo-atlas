# AmmarAikan/ACTIT-Platform

⭐ 10 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/AmmarAikan/ACTIT-Platform) · [官网](https://cti-gateway-vps.tailf2792f.ts.net/) · 组织维护

**面向 CTI 分析师的 AI 辅助威胁情报统一平台**

全栈网络威胁情报（CTI）平台，将外部情报源（CISA、CERT、NVD、RSS 等）与内部遥测（Dionaea、SSH、Web 日志、Wazuh）汇入同一分析师工作区，执行归一化、IoC 提取、BERT NER、关系抽取、可解释关联与风险评分，并支持 STIX 2.1 导出与经审核的 MISP 提交。采用 React 前端、FastAPI 后端与 PostgreSQL；AI 仅辅助抽取与分析，所有结果保留来源与证据链。定位为毕业设计原型，明确声明非商用 SOC 平台或 SIEM 替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DNRTI BERT NER 实体识别，带 sklearn 回退与缓存/分块推理
- 可解释关联：保留方法、原因、评分、来源事件与证据因子
- 可观测项优先的 STIX 2.1 导出与经人工审核的 MISP 提交
- 角色访问（admin/analyst/viewer）、审计日志与隐私审查

## 适用场景

- 将多个外部情报源与内部蜜罐/日志数据统一到单一分析流程
- 对告警做可解释关联，追溯评分背后的证据事件
- 以 STIX/MISP 格式向情报社区共享经审核的威胁情报

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L42: |AI-assisted extraction|DNRTI BERT NER, a resilient sklearn fallback, IoC extraction, relevance classification, and
> L50: ACTIT is a **production-validated graduation-project prototype**, not a commercial SOC platform or a replacement fo

## 星数曲线

```mermaid
xychart-beta
    title "AmmarAikan/ACTIT-Platform 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `13e66dbae7c5` · [字段定义](../../DATASET.md)*
