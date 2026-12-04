# nodstep/nodstep

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/nodstep/nodstep) · [官网](https://nodstep.com) · 组织维护

**让 AI 执行业务流程步骤、人工按规则审批的开源自托管平台**

Nodstep 是面向企业内部运营的开源工作流平台：团队用自然语言描述流程，平台生成可评审、可测试、版本化的工作流草案；AI 负责读取与执行步骤，凡改动数据或对外发消息的动作默认等待人工审批，除非规则允许自动通过。每次运行保留完整时间线与仅追加的审计日志。请求可来自网页收件箱、邮件、Slack、定时任务或外部系统事件；通过 MCP 服务器与 REST API 接入既有系统。支持 Docker Compose 自托管，Apache 2.0 许可，当前为早期版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言描述生成工作流草案，须经授权人员评审测试后启用
- 改动数据或对外发消息的动作默认等待人工审批，规则可放行
- 每个任务保留 AI 读取、产出、规则与决策的完整时间线，附仅追加审计日志
- 经 MCP 服务器与 REST API 接入外部系统，动作按读/写分类

## 适用场景

- 采购申请按支出限额自动审批、超限转经理处理
- 从票据/表格读取报销单与客户订单送审
- 客户与供应商回复由 AI 起草、人工审核后发出
- IT 团队在自托管环境把 AI 接入既有业务系统

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Nodstep is an open-source platform for bringing AI into the everyday work of
> L29: - **People stay in charge.** Anything that changes data or sends a message to
> L62: |**Connect existing systems**|Add actions from MCP servers and REST APIs, such as looking up an order or updating a

## 星数曲线

```mermaid
xychart-beta
    title "nodstep/nodstep 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c4060c66b62e` · [字段定义](../../DATASET.md)*
