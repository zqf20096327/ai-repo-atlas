# psd401/aistudio

⭐ 13 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/psd401/aistudio) · [官网](https://psd401.ai/aistudio) · 组织维护

**面向 K-12 教育的自托管多模型 AI 平台**

由 Peninsula School District 开发的 MIT 许可开源平台，部署在学区自有基础设施上，为教师和学生提供 GPT-5、Claude、Gemini 等模型的统一访问，以 API 计费替代按席位订阅。功能包括多模型聊天与对比、可视化无代码助手构建器、支持 OCR 与向量语义检索的知识库，以及面向 K-12 的内容安全监控（detect-and-log 模式）、PII 遥测、RBAC 与用量配额管理。技术栈为 Next.js + AWS（ECS Fargate、Aurora Serverless、Cognito），通过 AWS CDK 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nexus Chat 多模型对话与并排模型对比
- Assistant Architect 可视化 prompt 链无代码助手构建
- 知识库支持 PDF/DOCX/TXT 上传，OCR 与向量语义检索
- Amazon Bedrock Guardrails 内容安全检测与 RBAC、配额管理

## 适用场景

- 学区在自有基础设施上为学生和教师统一提供 AI 模型访问
- 教师无需编码创建定制 AI 助手
- 管理员追踪用量、控制成本并满足 COPPA/FERPA/CIPA 合规要求
- 通过 REST API 和 MCP 将平台能力接入外部应用

## 场景标签

`AI 助手` `OCR` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: AI Studio is an open-source platform that provides K-12 educators and students with access to cutting-edge generativ
> L121: - **AI Providers**: OpenAI (GPT-5), Anthropic (Claude), Google (Gemini), AWS Bedrock via AI SDK v6

## 星数曲线

```mermaid
xychart-beta
    title "psd401/aistudio 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-21", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5c03a81e1d2e` · [字段定义](../../DATASET.md)*
