# w8123/EnterpriseAgentFramework

⭐ 1,182 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/w8123/EnterpriseAgentFramework) · [官网](https://reachai.w8123.com:9443/) · 组织维护 · 中文 README

**让企业业务系统快速接入 AI 智能体的开发底座**

ReachAI 是面向 ERP、CRM、OA、eHR 等已有业务系统的企业级智能体开发底座，提供 Java/Spring Boot 后端与六语言 SDK（Java、C#、Python、Node.js、Go、PHP）及前端嵌入与页面操控组件。AI 以员工身份调用业务方法、操作页面，沿用原系统权限与事务；关键写操作支持参数冻结、人工审批与幂等防重。内置 Workflow 编排、流程进化、Skill 沉淀与统一运营监管。部署支持预构建镜像一条命令安装，或源码启动（JDK 17 + Maven + Node.js 20+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六语言后端 SDK 与前端页面操控组件（Embed Chat SDK、Page Bridge）
- 透传员工身份，原系统保留最终鉴权，写操作支持审批与防重
- Agent 探新→Workflow 固化→Skill 沉淀的演进闭环
- 平台 MCP 对接 Codex、Claude Code 等工具自动改造业务系统

## 适用场景

- 给存量 ERP/CRM 系统嵌入 AI 助手查数据、办业务
- 让 AI 以员工权限操作业务页面并保留审计记录
- 对关键写操作接入人工审批与幂等防重
- 用运营中心统计各部门员工的 AI 使用情况

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向 ERP、CRM、OA、eHR、工单、商城等已有与在研系统的开源企业级智能体开发底座。
> L67: ReachAI 把智能体内核、模型网关、知识检索、隔离沙箱、身份透传、写操作审批与页面操控全部封装为标准组件，开发者不用从零拼装 AI 基础设施：
> L71: |**后端接入 SDK（6 语言 · MIT）**|Java（Spring Boot 2/3 Starter）、C#、Python、Node.js、Go、PHP；老系统支持 OpenAPI / Postman / HAR 零代码导

## 星数曲线

```mermaid
xychart-beta
    title "w8123/EnterpriseAgentFramework 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1066 --> 1192
    line [1076, 1084, 1099, 1109, 1119, 1136, 1148, 1160, 1167, 1170, 1169, 1119, 1096, 1098, 1099, 1121, 1132, 1137, 1174, 1182]
```

2026-12-01 1,076 → 2027-01-01 1,182（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f759df94bd71` · [字段定义](../../DATASET.md)*
