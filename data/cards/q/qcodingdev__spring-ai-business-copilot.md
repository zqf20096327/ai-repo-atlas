# qcodingdev/spring-ai-business-copilot

⭐ 10 · Java · MIT · 推送 2026-10-26 · [GitHub](https://github.com/qcodingdev/spring-ai-business-copilot) · [官网](https://gitee.com/qcodingdev/spring-ai-business-copilot) · 个人维护 · 中文 README

**面向 Java 开发者的企业 AI 应用全栈参考实现**

基于 Java 21、Spring Boot 4.1 与 Spring AI 2.0 的模块化单体应用，提供五个业务域工作台：数据（Text-to-SQL 只读查询）、企业知识（引用型 RAG 问答与质量审核队列）、客服工单草稿、业务报告生成、招聘与员工服务。内置 guardrails、human-in-the-loop 确认、审计记录与企业就绪检查；支持 OpenAI 兼容聊天与嵌入端点、可选 OIDC 企业身份接入，经 Docker Compose 一键运行，界面为 Vue 3 + TypeScript 双语 SPA。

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

- 五大业务模块：Text-to-SQL、引用型知识问答、工单草稿、报告生成、HR 辅助
- guardrails 校验 + 单次确认的 human-in-the-loop + 审计留存
- OpenAI 兼容聊天/嵌入端点可独立配置，未配 key 也可浏览非 AI 路径
- 可选 OIDC 企业身份与 ADMIN/OPERATOR/REVIEWER 角色划分

## 适用场景

- 学习 Spring AI 时对照可运行项目理解 RAG 与 SQL 生成流程
- 以某个业务模块为起点改造为企业内部 AI 应用
- 参考其 guardrails、人工确认与审计设计做企业 AI 治理评估

## 场景标签

`数据分析` `RAG` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L22: If you are learning or building enterprise AI applications with Java / Spring AI, this project provides a runnable 
> L3:  Build real AI business applications with Java and Spring AI.
> L47: docker compose up --build

## 星数曲线

```mermaid
xychart-beta
    title "qcodingdev/spring-ai-business-copilot 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3ae3b6dfb45e` · [字段定义](../../DATASET.md)*
