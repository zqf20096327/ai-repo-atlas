# Itay-guttman/ERP4

⭐ 23 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Itay-guttman/ERP4) · [官网](https://erp-4.com) · 个人维护

**自托管 AI-native ERP，覆盖会计销售库存等模块**

面向中小企业、自托管运行于自有服务器的 ERP 系统，内核为希伯来语与英语双语。功能覆盖总账、销售与应付应收、仓库库存与银行对账、项目管理看板。AI 机制：通过自然语言描述生成字段、表与界面；提供 REST API、MCP 服务器（Claude Code/Codex/Cursor）、TypeScript SDK 与 CLI；支持自选 AI 供应商且可在无 AI 下运行。核心以 Sustainable Use License 免费，部分 .custom 模块需付费许可，以色列报税与迁移功能为付费模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- prompt-built screens：通过描述添加字段、表和屏幕
- Headless：REST API、MCP 服务器、TypeScript SDK 与 CLI 全功能可达
- Bring your own AI：Claude/OpenAI/Gemini/Azure OpenAI 或 OpenAI 兼容模型，无 AI 也可运行
- Docker 一键脚本安装，自动生成密码密钥并启动 PostgreSQL

## 适用场景

- 在自己的服务器上运行会计、销售、采购与库存管理
- 用自然语言描述快速生成 ERP 界面与表结构
- 通过 MCP/SDK 将 ERP 功能接入开发工作流
- 以色列本地化报税与统一文件申报（付费模块）

## 场景标签

 · 领域:企业应用/ERP

## 证据(README 行号)

> L9: ERP4 is source-available and fully self-hosted: your PostgreSQL, your server, your AI provider.
> L31: - **Bring your own AI:** Claude, OpenAI, Gemini, Azure OpenAI or an OpenAI-compatible model on
> L32:  your own network. ERP4 works without AI too.

## 星数曲线

```mermaid
xychart-beta
    title "Itay-guttman/ERP4 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 23, 23]
```

2026-12-03 20 → 2026-12-19 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3b1801efb080` · [字段定义](../../DATASET.md)*
