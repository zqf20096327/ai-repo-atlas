# lektohq/lekto

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/lektohq/lekto) · [官网](https://lekto.dev) · 组织维护

**自托管文档管理系统：OCR 识别、可解释分类与混合搜索**

Lekto DMS 是一个自托管、无头（headless）的文档管理系统，以 REST API 为唯一入口，Web UI、MCP 服务器与迁移客户端均作为其客户端。文档经上传、邮件或 API 进入后，通过 OCRmyPDF 做文本识别，再由语言模型、分类器、相似文档与文本事实共同提出归档建议，并给出绿/黄/红三色判定，每一步可记录与复现；支持事实与关系抽取、IMAP 邮件接入、版本化规则、词义混合搜索、TOTP/OpenID 登录与基于空间的权限。当前处于 beta，声明可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可解释的文档归档：语言模型、分类器、相似文档与文本事实共同提出建议，判定可复现
- 混合搜索：词语与语义在同一查询中，且在调用者权限范围内
- IMAP 邮箱接入（密码或 OAuth 2.0），附件自动转为文档
- 提供 MCP 服务器供 Claude 等 AI 客户端连接

## 适用场景

- 自托管管理个人或家庭实验室的纸质文档数字化与归档
- 从 Paperless-ngx 迁移到支持可解释分类的系统
- 通过 MCP 让 AI 客户端检索和管理文档库
- 按空间与规则自动处理邮件附件归档

## 场景标签

`语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L16: **Lekto DMS** is a self-hosted, headless document management system. It reads every document,
> L25: - **Explainable intake.** Upload, mail or API → text recognition (OCRmyPDF, PDF/A) → a language
> L44: - **Integration.** A REST API, signed webhooks, server-sent events and an MCP server for Claude

## 星数曲线

```mermaid
xychart-beta
    title "lektohq/lekto 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-30"]
    y-axis "stars" 4 --> 16
    line [5, 10, 11, 12, 13, 14, 15, 15]
```

2026-11-21 5 → 2026-12-30 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4b214c089880` · [字段定义](../../DATASET.md)*
