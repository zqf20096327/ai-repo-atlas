# w8123/EnterpriseAgentFramework

⭐ 1,119 · Java · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/w8123/EnterpriseAgentFramework) · 组织维护 · 中文 README

**面向企业的智能体平台：让 AI 在现有 OA/ERP/CRM 中以员工身份办业务**

ReachAI 是面向已有业务系统智能化改造的企业级智能体开发平台，提供六语言 SDK（Java/C#/Python/Node.js/Go/PHP）与 OpenAPI/HAR 零代码导入双轨接入，AI 按登录员工本人身份与权限调用原系统接口。核心机制包括 DENY 优先 ACL、写操作冻结审批、双引擎编排（Agent + GraphSpec v2 Workflow）、本地 Milvus + 外部 RAGFlow/ima/Dify 知识库融合、写操作审计与每日自动评测。部署依赖 Docker、JDK 17、MySQL 8 等。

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

- 六语言 SDK 与 OpenAPI/HAR/curl 零代码批量导入接入
- 按员工本人身份穿透调用，写操作冻结参数审批后单次执行
- Agent + GraphSpec v2 Workflow 双引擎，支持导入 Dify/n8n 并导出三语言源码
- 平台 AI 自举：Codex/Claude Code 经 MCP 受控管理平台

## 适用场景

- 为 ERP/OA/CRM 嵌入 AI 页面助手，让 AI 查数据、填表单
- 员工用自己的 Claude Code/Codex 免开号直接办理业务
- 企业需要写操作审批、审计与原系统权限保留的 AI 接入
- 定时任务与 Webhook 驱动业务自动化（日报推送、工单分派）

## 场景标签

`Agent 框架` `工作流自动化` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  快速、安全完成业务系统智能化改造： 让 AI 以员工本人身份查数据、填表单、办业务
> L108: - **生产级执行内核**：支持逐字流式与中断、JSON Schema 严格输出、多模态图片、有界只读 ReAct 循环、Python 沙箱、Docling 文档抽取、外部 MCP 调用与并发 DAG。
> L125: - **真实身份与写操作审批**：九大凭证域隔离、DENY 优先调用权限；写操作冻结参数提交审批，通过后仅以员工身份单次执行，原系统保留最终鉴权。

## 星数曲线

```mermaid
xychart-beta
    title "w8123/EnterpriseAgentFramework 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 1044 --> 1181
    line [1055, 1057, 1058, 1057, 1065, 1070, 1076, 1084, 1099, 1109, 1119, 1136, 1148, 1160, 1167, 1170, 1169, 1119, 1119]
```

2026-11-20 1,055 → 2026-12-19 1,119（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b8212a713c86` · [字段定义](../../DATASET.md)*
