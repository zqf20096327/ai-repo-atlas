# edmozley/freeitsm

⭐ 143 · PHP · MIT · 推送 2026-12-04 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，24 模块含 AI 功能**

基于 PHP + MySQL（支持 WAMP/XAMPP/LAMP/Docker）的自托管 IT 服务管理平台，含工单、资产、知识库、变更、问题、CMDB、工作流、LMS 等 24 个模块及最终用户自助门户。AI 功能包括回复清理、知识问答、表单生成、课程编写、RCA 起草等，通过自带 API key（Anthropic/OpenAI/OpenRouter/Azure OpenAI）或自有模型服务器（Ollama、LM Studio、vLLM 或任意 OpenAI 兼容端点）接入，无云端回退。MIT 许可，无按坐席收费。Docker 部署含内置定时任务与 HTTPS 证书生成流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个集成模块覆盖工单、资产、CMDB、工作流、LMS 等
- AI 功能自带 key 或接入自有模型服务器（Ollama/LM Studio/vLLM/OpenAI 兼容端点）
- 多渠道转工单：邮件、WhatsApp、Telegram、Slack、Teams、Mattermost、网页聊天
- 模块可按需关闭，升级不删除数据，Docker 一键部署

## 适用场景

- 企业自托管工单与 IT 资产管理
- 通过自助门户让无企业邮箱的员工提交请求
- 在私有模型服务器上使用 AI 工单助手而不出内网

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L16: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L22: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 109 --> 146
    line [119, 112, 121, 123, 124, 125, 127, 129, 130, 131, 132, 133, 134, 135, 138, 139, 140, 141, 142, 143]
```

2026-11-02 119 → 2026-12-05 143（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `80b50c30b66e` · [字段定义](../../DATASET.md)*
