# jgouviergmail/LIA-Assistant

⭐ 80 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com/) · 个人维护

**自托管的个人/家庭多 agent 对话助手，整理邮件与会议记忆**

自托管的个人 AI 助手平台：将邮件、会议记录、待办与文档汇入关系视图，提供长期记忆、个人日志、知识空间（混合检索）、多 agent 编排与人审批准（Human-in-the-Loop）机制，覆盖 6 种语言。通过引导式安装脚本部署在用户自己的服务器上，要求 Linux 主机与 Docker Compose、Git、Python；安装过程请求 Anthropic 与 DeepSeek 密钥，Gemini 密钥为可选。许可证为 AGPL v3，软件免费但托管与连接的服务可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 多 agent 编排与 Human-in-the-Loop 审批机制
- 长期记忆自动抽取、可编辑导出（CSV/JSON），个人日志分层生成用户画像
- 知识空间支持 20+ 文档格式、pgvector+BM25 混合检索、OCR 扫描件、云盘同步
- 引导式 install.sh 部署，支持 LAN/反向代理/Caddy HTTPS，多架构镜像含 Raspberry Pi ARM64

## 适用场景

- 会面前汇总与某人的往来邮件、会议纪要和待办承诺
- 自建服务器上托管家庭/个人的 AI 助手并管理记忆与文档
- 邮件草稿先审阅批准再发送，AI 操作全程可控

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L4: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, t
> L159: |Act, under your control|Orchestration, approvals, calls, creation, browser work and tickets|
> L183: - Personal document bases in 20+ formats with hybrid search (pgvector cosine + BM25), Google Drive and OneDrive fo

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-30"]
    y-axis "stars" 74 --> 81
    line [76, 78, 79, 75, 79, 80, 80]
```

2026-10-28 76 → 2026-11-30 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `06e238eeeb6d` · [字段定义](../../DATASET.md)*
