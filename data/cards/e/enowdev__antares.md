# enowdev/antares

⭐ 101 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/enowdev/antares) · [官网](https://antares.enowx.ai) · 个人维护

**自托管单二进制的 AI 渗透测试 Agent 与助手，供授权安全测试**

以 Go 编写、打包为单一静态二进制的自托管 AI Agent：面向获得授权的安全测试人员，内置 7,000+ 条测试流程，可对 Web 应用（OWASP）、API 进行映射与测试，记录带复现步骤的发现并生成报告。Agent 具备文件读写、持久 shell、真实 Chromium 浏览器、浏览器指纹 HTTP 请求、长期记忆与内置 RAG 检索，通过 Telegram/Discord 应答，支持专家角色分工与子 Agent 委派。声明为早期版本，接口仍在变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一静态二进制，内嵌 Go 后端、React 仪表盘与终端 UI
- 内置 7,000+ 授权测试流程与专家角色（含安全测试角色集）
- 真实浏览器工具（DevTools 协议驱动 Chromium，含隐身模式）
- 内置混合检索 RAG（HNSW 向量图 + FTS5/tsvector 词法索引）

## 适用场景

- 对授权目标执行 Web 应用与 API 渗透测试并生成报告
- 通过 Telegram/Discord 远程驱动 Agent 执行任务
- 在自有机器上运行接入自有模型的 Agent 工作区
- 为长时任务提供记忆、目标维持与重复防护的 Agent 运行框架

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  A self-hosted AI pentest agent and assistant, in one binary.
> L28: - **Authorized penetration testing.** Point it at a target you may test:
> L31:  Over 7,000 testing procedures ship inside the binary; nothing exploitative,

## 星数曲线

```mermaid
xychart-beta
    title "enowdev/antares 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 97 --> 103
    line [98, 99, 100, 101, 102, 101, 102, 101, 102, 101, 101]
```

2026-12-04 98 → 2027-01-02 101（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b28c48db0d8d` · [字段定义](../../DATASET.md)*
