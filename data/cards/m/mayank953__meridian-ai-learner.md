# mayank953/meridian-ai-learner

⭐ 19 · TypeScript · 推送 2026-10-31 · [GitHub](https://github.com/mayank953/meridian-ai-learner) · 个人维护

**学习型多智能体采购审计与 RAG 文档问答演示应用**

FastAPI + React 构建的示例应用，含两个功能：上传 PDF 后以自然语言提问、应用仅基于文档内容回答（RAG，Chroma 或 Vertex AI Vector Search 检索）；以及粘贴采购请求，由风险、税务、控制三个 agent 审查后由 CFO 步骤输出一份带决策的备忘录。README 明确示例公司与数据均为虚构，审计检查由 AI 基于通用知识完成（汇率检查除外），定位为学习该项目如何构建的教程素材，非真实合规工具。本地模式仅需 Gemini API key，云端部署依赖 Google Cloud 并产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 文档问答：PDF 上传、嵌入检索（Chroma 本地 / Vertex AI Vector Search 云端）、仅凭文档回答
- 三 agent 采购审计流程：风险/税务/控制各出报告，CFO 步骤汇总为 approved/conditional hold/rejected 决策备忘录
- APP_MODE 一个开关切换本地与云端，代码不变
- docs/ 目录含逐步讲解、练习与可运行示例；17 个离线测试

## 适用场景

- 学习 FastAPI、LangChain、RAG 与多 agent 应用的项目结构
- 在自己的 PDF 文档上做仅基于文档内容的问答
- 参考其架构搭建采购/合同审查类的 agent 流程
- 按 DEPLOY.md 练习部署到 Google Cloud Run

## 场景标签

`多智能体` `文档问答` `RAG` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 1. **Ask questions about your documents.** Upload PDFs (policies, contracts, reports), then ask in plain English. Th
> L6: 2. **Check a purchase before paying.** Paste a purchase request. Three AI "specialists" review it (risk, tax, accoun
> L10: > The "checks" in the audit are done by the AI from its general knowledge (only the exchange-rate check uses a live

## 星数曲线

```mermaid
xychart-beta
    title "mayank953/meridian-ai-learner 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-24 17 → 2026-12-23 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `91aa502cfdb0` · [字段定义](../../DATASET.md)*
