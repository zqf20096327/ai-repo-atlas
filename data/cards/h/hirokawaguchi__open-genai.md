# hirokawaguchi/open-genai

⭐ 142 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hirokawaguchi/open-genai) · 个人维护

**让日本数字厅源内（GENAI）在本地 LLM 环境运行的改造项目**

非官方 fork，将依赖 AWS/Azure/GCP 云服务的政府 AI「源内」改造为本地闭环：SAML 认证由 Keycloak（IdP）+ FastAPI backend（SP）实现，LLM 调用走 OpenAI 兼容 API（默认 Ollama /v1），聊天记录存 SQLite，RAG 用 Qdrant，转录用 faster-whisper，图像生成用本机 Stable Diffusion。另为自治体/闭网场景新增审计日志、用户 CSV 管理、模型管控、禁语/PII 检测、多租户等治理功能，通过 docker-compose 提供开发/生产 TLS/闭网 HTTP 三套配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云服务全量本地替换：Cognito→Keycloak、Bedrock→OpenAI 兼容 API、DynamoDB→SQLite、S3→SeaweedFS
- LLM 后端可切换：默认 Ollama /v1，支持 vLLM/LM Studio/任意 OpenAI 兼容服务器
- 面向自治体的治理功能：3 年以上审计日志、模型利用控制、禁止语/个人信息检测、契约终止时完全删除
- 提供 RAG、Whisper 转录、图像生成、文档生成等多个 AI 应用（exApp）与 MCP 服务

## 适用场景

- 在无外网的政务/闭域环境中部署本地化政府 AI 平台
- 为自治体提供带审计与权限治理的团队级知识库问答
- 用本地 LLM 替换云托管的聊天/转录/图像生成服务

## 场景标签

`图像生成` `文档问答` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L10: デジタル庁がオープンソースで公開したガバメント AI「源内（GENAI）」を、
> L64: 1. **自治体実務を想定した機能** — 監査ログ（3 年以上保持）、利用者 CSV 一括管理、モデル利用制御、禁止語／個人情報検知（添付警告・ナレッジラベル、任意の GiNZA NER）、プロンプトテンプレート、ノートブック（
> L128: |RAG（ベクトル検索・埋め込み）|OpenSearch / Bedrock Knowledge Base|**Qdrant** ＋ Ollama `mxbai-embed-large`（`rag-app` として）|

## 星数曲线

```mermaid
xychart-beta
    title "hirokawaguchi/open-genai 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 140 --> 143
    line [142, 141, 142, 142]
```

2026-11-23 142 → 2026-12-22 142（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4b76746ee8e6` · [字段定义](../../DATASET.md)*
