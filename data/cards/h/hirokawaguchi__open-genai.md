# hirokawaguchi/open-genai

⭐ 141 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hirokawaguchi/open-genai) · 个人维护

**在完全本地环境运行日本数字厅政府 AI「源内」的开源项目**

将数字厅开源的政府 AI「源内（GENAI）」改造为完全本地部署的非官方项目：SAML 认证改由 Keycloak + FastAPI backend 承担，LLM 调用走 OpenAI 兼容 API（默认 Ollama），RAG 用 Qdrant，转录用 faster-whisper，图像生成接本地 Stable Diffusion，聊天历史与团队管理改用 SQLite。面向自治体/封闭网络场景，补充审计日志、用户 CSV 管理、模型策略、敏感词与个人信息检测等治理功能，以 docker-compose 提供开发、生产 TLS 与闭域验证三种部署形态。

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

- 云端依赖全部替换为开源本地组件（Cognito→Keycloak、Bedrock→OpenAI 兼容 API、DynamoDB→SQLite、S3→SeaweedFS）
- RAG（Qdrant + mxbai-embed-large）、转录（faster-whisper/CPU）、图像生成以「AI 应用」形式接入
- 自治体治理功能：审计日志（3 年以上保持）、模型利用控制、禁止语/个人信息检测、契约终止时完全删除
- 多租户（栋+团队）模型与 nginx 单入口、生产 TLS/闭域 HTTP 验证部署

## 适用场景

- 自治体在封闭网络（LGWAN）内自托管源内 AI 平台
- 以团队为单位搭建本地 RAG 知识库与聊天助手
- 需要本地完成文档转录与图像生成且数据不出内网

## 场景标签

`图像生成` `RAG` `语音识别` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: デジタル庁がオープンソースで公開したガバメント AI「源内（GENAI）」を、
> L31: - LLM 呼び出しを **OpenAI 互換 API** 経由で行う（既定は Ollama の `/v1`。vLLM / LM Studio / OpenAI など任意の OpenAI 互換サーバに切替可）
> L64: 1. **自治体実務を想定した機能** — 監査ログ（3 年以上保持）、利用者 CSV 一括管理、モデル利用制御、禁止語／個人情報検知（添付警告・ナレッジラベル、任意の GiNZA NER）、プロンプトテンプレート、ノートブック（

## 星数曲线

```mermaid
xychart-beta
    title "hirokawaguchi/open-genai 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-16", "2026-12-17"]
    y-axis "stars" 140 --> 143
    line [141, 142, 141, 141]
```

2026-11-18 141 → 2026-12-17 141（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `708617f02bd2` · [字段定义](../../DATASET.md)*
