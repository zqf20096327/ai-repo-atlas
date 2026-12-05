# byerlikaya/Septum

⭐ 10 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/byerlikaya/Septum) · [官网](https://byerlikaya.github.io/Septum) · 个人维护

**本地脱敏中间件：让云 LLM 处理文档不泄露个人数据**

隐私优先的 AI 中间件：用户上传文档并向 ChatGPT、Claude、Gemini 等云 LLM 提问时，数据离开本机前先经本地检测将个人信息替换为占位符，云端返回的答案再在本机还原真实值。内置 17 个法规包（GDPR/KVKK/HIPAA 等同时适用，取最严格规则），提供审批门（发送前查看掩码请求）、无原始个人数据的审计日志，并支持 MCP server 与 REST API。MIT 许可，通过 Docker Compose 一键启动全栈，另有气隙部署与源码安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 PII 检测与占位符掩码，答案在本机自动还原
- 17 个内置法规包同时适用，最严格规则优先
- 审批门：发送前展示掩码问题、检索片段与完整请求
- 含 MCP server 与 REST API 的审计日志

## 适用场景

- 让团队用云 LLM 查询含敏感信息的内部文档
- 需要同时满足 GDPR/KVKK/HIPAA 合规的 AI 问答
- 气隙环境下的分区分隔部署

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L30: Septum is a privacy-first AI middleware. You upload your own documents and ask questions about them, or chat, with 
> L34: Septum applies several privacy regulations at once (17 built-in packs; the most restrictive rule wins) and keeps an
> L52: docker compose -f docker-compose.standalone.yml up --build

## 星数曲线

```mermaid
xychart-beta
    title "byerlikaya/Septum 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b5e8a9c25166` · [字段定义](../../DATASET.md)*
