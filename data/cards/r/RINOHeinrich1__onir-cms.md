# RINOHeinrich1/onir-cms

⭐ 13 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/RINOHeinrich1/onir-cms) · 个人维护

**自托管 AI 潜客挖掘与会话 CMS，多组织管理**

面向销售/潜客挖掘场景的开源 CMS：创建公开聊天链接、按链接配置 AI 行为（简单/专家模式）、收集并生成潜客档案（Markdown/PDF 导出）、管理知识源与图片库，支持多组织隔离、角色与数据隔离。技术栈为 Next.js 16 + PostgreSQL 16，MIT 许可，处于 alpha（0.x）阶段，API 与数据库模式可能变化；附件上传不做 OCR/AI 分析。提供 Docker 与 Node.js 两种部署方式，发布 GHCR 镜像，支持自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 公开聊天链接支持加密令牌、过期、撤销与访客同意
- OpenAI 兼容的多模型配置：密钥加密、模型目录、按链接指派模型
- 多组织（multitenancy）隔离与角色管理
- 潜客档案生成、Markdown 与 PDF 导出

## 适用场景

- 通过聊天链接收集并筛选潜在客户信息
- 自托管一个多组织的 AI 会话管理系统
- 从对话记录生成潜客档案并导出 PDF

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **ONIR CMS** est un CMS open source de prospection et de conversation assistée par IA.
> L4: Il permet de créer des liens de chat publics, de collecter des informations qualifiées,
> L30: - **Fournisseurs IA OpenAI-compatible** : clés chiffrées, catalogue de modèles, modèle par

## 星数曲线

```mermaid
xychart-beta
    title "RINOHeinrich1/onir-cms 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 4 --> 14
    line [5, 13, 13]
```

2026-12-03 5 → 2027-01-02 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `254293d05d88` · [字段定义](../../DATASET.md)*
