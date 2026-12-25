# enowdev/antares

⭐ 101 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/enowdev/antares) · [官网](https://antares.enowx.ai) · 个人维护

**自托管 AI 渗透测试 agent，单二进制运行，面向授权安全测试**

以单个 Go 二进制交付的自托管 agent 工作区：内置 7,000 余条测试流程，由专家角色分工（只读审查、浏览研究、报告撰写等 13 个角色）执行授权渗透测试，记录带复现步骤的发现并生成报告。工具面覆盖文件读写、持久 shell、DevTools 协议驱动的真实浏览器、带指纹的 HTTP 请求、长期记忆与内置 RAG 检索（混合搜索加 rerank）。支持 Telegram/Discord 接入、斜杠命令、技能与 MCP 服务器的目录式安装，存储可插拔（SQLite/Postgres/memory）。仅限授权测试用途。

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

- 单二进制包含 Go 后端、React 面板与终端 UI，Linux/macOS/Windows 桌面应用
- 内置 7,000+ 测试流程与 13 个专家角色，记录发现并生成渗透测试报告
- 真实浏览器工具（Chromium over DevTools）与浏览器指纹 HTTP 请求
- 长期记忆、RAG 混合检索与跨会话搜索内置于每轮对话

## 适用场景

- 对授权目标执行 Web 应用与 API 的 OWASP 测试并产出报告
- 通过 Telegram/Discord 远程与 agent 交互执行任务
- 自托管环境接入自有模型端点运行安全测试工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  A self-hosted AI pentest agent and assistant, in one binary.
> L28: - **Authorized penetration testing.** Point it at a target you may test:
> L31:  Over 7,000 testing procedures ship inside the binary; nothing exploitative,

## 星数曲线

```mermaid
xychart-beta
    title "enowdev/antares 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 94 --> 103
    line [95, 96, 97, 98, 99, 100, 101, 102, 101, 102, 101, 101]
```

2026-11-26 95 → 2026-12-25 101（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5d58b4880893` · [字段定义](../../DATASET.md)*
