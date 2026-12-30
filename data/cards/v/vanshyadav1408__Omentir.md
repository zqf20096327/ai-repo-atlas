# vanshyadav1408/Omentir

⭐ 69 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vanshyadav1408/Omentir) · [官网](https://omentir.com) · 个人维护

**自托管 LinkedIn 自动化与 AI SDR 工作区**

开源 LinkedIn 外联自动化与 AI 销售工具：查找合格线索、起草个性化触达信息、按人工节奏执行营销活动、处理回复，通过 MCP 服务器接入 Claude、ChatGPT、Grok、Cursor 等客户端。提供托管云版本与自托管两种路径，自托管需外部 Firebase/Firestore、Gemini API、Typesafe API 及生产环境下的住宅代理，支持 Docker 与 Bun 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 服务器接入 Claude、ChatGPT、Grok、Cursor 等客户端
- 自托管与云托管共用同一代码库
- 支持 Docker（amd64/arm64）与 Bun 两种运行方式
- 通过内置客户端连接 LinkedIn，无需第三方 LinkedIn API 厂商

## 适用场景

- 自托管管理 LinkedIn 线索挖掘与外联营销活动
- 在聊天或编程客户端中通过 MCP 调用 LinkedIn 工具
- 替代闭源 LinkedIn 自动化订阅服务

## 场景标签

`工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Omentir is an open-source alternative to LinkedIn outreach and automation tools like HeyReach and Gojiberry.
> L9: It's an AI sales workspace for finding qualified LinkedIn prospects, drafting contextual outreach, running human-pac
> L135: 4. Create an Anthropic API key at `platform.claude.com` and set `CLAUDE_MODEL` (for example `claude-haiku-5-5`). C

## 星数曲线

```mermaid
xychart-beta
    title "vanshyadav1408/Omentir 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 55 --> 70
    line [56, 59, 61, 62, 64, 63, 64, 65, 66, 68, 69, 69]
```

2026-12-01 56 → 2026-12-30 69（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `467129fdfe51` · [字段定义](../../DATASET.md)*
