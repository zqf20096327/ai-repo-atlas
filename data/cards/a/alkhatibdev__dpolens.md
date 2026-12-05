# alkhatibdev/dpolens

⭐ 18 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/alkhatibdev/dpolens) · [官网](https://dpolens.com) · 个人维护

**自托管 MCP 服务器：为 AI 编码助手提供隐私政策与法律的精确版本化引用**

以 MCP 服务器形式运行的合规资料层：内置四个工具，供 AI 编码助手检索和逐字读取法律条款与组织政策，并附带条款键、版本号与生效日期。法律以官方来源打包（GDPR、UAE PDPL），自有政策从 Word/Markdown 文件解析为不可变版本。检索为词义混合搜索，运行在 CPU 上，不调用 LLM、无需 API key。随附仪表盘、仅追加的哈希链治理日志、去个人化的提问日志与 HTTP API，通过 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供四个工具，逐字引用条款并标注版本与生效日期
- 政策解析不依赖 AI 模型，发布为不可变版本
- 词义混合搜索在 CPU 上运行，无需 LLM 与 API key，支持英文与阿拉伯文
- append-only 哈希链治理日志与去个人化提问日志

## 适用场景

- 让 AI 编码助手写代码前先检索隐私政策条款并附带出处
- 自托管管理组织隐私政策并向 AI 助手提供版本化引用
- 通过社区版无登录查询公开隐私法律条款
- 为数据保护合规审计留存治理日志

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3:  DPOLens is an open-source MCP server that gives your AI coding assistant your
> L40: - **An MCP server** with four tools to search and read the law and your policies, quoting each
> L45: - **Your own policies**, from Word or Markdown files, read into clauses without an AI model and
> L47: - **Search by words and by meaning**, in English and Arabic, on the CPU, with no LLM and no API

## 星数曲线

```mermaid
xychart-beta
    title "alkhatibdev/dpolens 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 19
    line [3, 10, 11, 17, 18, 18]
```

2026-10-26 3 → 2026-12-05 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `895224209c44` · [字段定义](../../DATASET.md)*
