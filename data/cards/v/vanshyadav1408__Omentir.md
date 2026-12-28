# vanshyadav1408/Omentir

⭐ 69 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vanshyadav1408/Omentir) · [官网](https://omentir.com) · 个人维护

**自托管 LinkedIn 自动化与 AI 销售助手，可接入聊天代理**

开源的 LinkedIn 外联与自动化工作台，定位为 HeyReach、Gojiberry 的自托管替代：查找合格线索、生成语境化外联消息、以拟人节奏运行活动并处理回复。部署依赖外部托管服务：Firebase/Firestore、生产环境住宅代理、Gemini API key（网络搜索）与 Typesafe API key（线索评分，缺则跳过全部线索）。Claude 负责写消息、评分与分类，本地模式缺 Anthropic key 拒绝启动。提供 MCP 端点与 Agent API 供聊天代理和脚本调用，支持 Docker 与 Bun 两种运行方式。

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

- 提供 MCP 端点与 Bearer token REST API，供 Claude/ChatGPT/Cursor 等代理连接
- Steal Customers 代理：输入竞品公司 URL 发现线索
- 本地单工作区登录含密码、Origin 校验、暴力破解限速与 Cookie 加固
- Docker 镜像内置 Chromium，支持 amd64/arm64

## 适用场景

- 自托管管理 LinkedIn 外联活动而不把密码交给第三方
- 在聊天代理中通过 MCP 工具创建和管理线索发现代理
- 销售团队批量发现线索并自动起草语境化外联消息

## 场景标签

`工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Omentir is an open-source alternative to LinkedIn outreach and automation tools like HeyReach and Gojiberry.
> L133: 4. Create an Anthropic API key at `platform.claude.com` and set `CLAUDE_MODEL` (for example `claude-haiku-5-5`). C
> L7: It's an AI sales workspace for finding qualified LinkedIn prospects, drafting contextual outreach, running human-pac

## 星数曲线

```mermaid
xychart-beta
    title "vanshyadav1408/Omentir 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 55 --> 70
    line [56, 59, 61, 62, 64, 63, 64, 65, 66, 68, 69, 69]
```

2026-11-29 56 → 2026-12-28 69（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3f8f19bdbef7` · [字段定义](../../DATASET.md)*
