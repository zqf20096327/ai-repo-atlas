# hirokawaguchi/open-genai

⭐ 142 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hirokawaguchi/open-genai) · 个人维护

**本地化运行日本数字厅源内(GENAI)的开源替代后端项目**

将日本数字厅开源的政府 AI「源内（GENAI）」改为完全本地运行的未官方项目：以 Keycloak 替代 Cognito 做 SAML 认证，FastAPI 后端替代 Lambda/云 API，Ollama 等 OpenAI 兼容 API 替代 Bedrock，Qdrant 承担 RAG 向量检索，faster-whisper 提供转录，Stable Diffusion 提供图像生成，聊天历史与团队管理存于 SQLite。面向自治体/封闭网络场景，追加审计日志、模型使用控制、违禁词与个人信息检测、多租户（栋+团队）等治理功能，通过 docker-compose 提供开发/生产 TLS/封闭验证三种部署配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 Cognito/Lambda/Bedrock/DynamoDB/S3 等云依赖替换为 Keycloak/FastAPI/Ollama/SQLite/SeaweedFS
- 内置 RAG（Qdrant）、转录（faster-whisper）、图像生成（Stable Diffusion）等 AI 应用
- 面向自治体封闭网络的治理功能：审计日志（3年以上）、CSV 批量用户管理、模型与输入限制策略
- 多租户架构（栋+团队）与 Dify 工作流应用代理

## 适用场景

- 在 LGWAN 等封闭网络中本地运行政府型 AI 问答
- 自治体团队知识库 RAG 检索与行政文书生成
- 需要审计日志与个人信息检测的本地 LLM 部署

## 场景标签

`聊天机器人` `RAG` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: **完全ローカル環境 × ローカル LLM（OpenAI 互換 API）** で動かすためのプロジェクトです。
> L31: - LLM 呼び出しを **OpenAI 互換 API** 経由で行う（既定は Ollama の `/v1`。vLLM / LM Studio / OpenAI など任意の OpenAI 互換サーバに切替可）
> L48: その後、**実際の自治体（閉域・LGWAN 等）で使う**ことを想定し、思想と構成を大きく広げています。

## 星数曲线

```mermaid
xychart-beta
    title "hirokawaguchi/open-genai 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 140 --> 143
    line [142, 141, 142, 142]
```

2026-11-26 142 → 2026-12-25 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3536ab66512e` · [字段定义](../../DATASET.md)*
