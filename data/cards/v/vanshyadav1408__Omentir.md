# vanshyadav1408/Omentir

⭐ 69 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vanshyadav1408/Omentir) · [官网](https://omentir.com) · 个人维护

**自托管 LinkedIn 自动化与 AI SDR 工具**

开源 LinkedIn 自动化工具与 AI SDR，提供线索筛选评分、AI 起草触达消息、人类节奏的序列投放与回复草稿。内置五种代理类型（如 Steal Customers、Intent Signals），围绕工作区简介、统一收件箱、多发送者、每日配额与账号健康管理组织。通过自带 MCP 服务器供 Claude、ChatGPT、Cursor 等客户端调用，也提供 REST API。自托管需 Firebase/Firestore、Anthropic 与 Gemini API key、Typesafe key，生产环境需住宅代理；支持 Docker 或 Bun 运行。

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

- 五种代理类型：线索+触达、仅线索、仅触达、Steal Customers、Intent Signals
- 自带 MCP 服务器，Claude/ChatGPT/Cursor 可通过 Connector 或 Bearer token 调用
- 多发送者、每日配额、发送时间窗、账号健康视图等投放控制
- 提供 Docker（amd64/arm64，镜像含 Chromium）与 Bun 两种自托管运行方式

## 适用场景

- 按筛选条件自动寻找并评分 LinkedIn 潜在客户
- 以 AI 起草、人工节奏发送的序列化触达活动
- 在聊天客户端中通过自然语言创建和管理外联代理
- 自托管替代订阅制 LinkedIn 外联工具

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Omentir is an open-source LinkedIn automation tool and AI SDR. It is a self-hosted alternative to HeyReach, Expandi 
> L164: 4. Create an Anthropic API key at `platform.claude.com` and set `CLAUDE_MODEL` (for example `claude-haiku-5-5`). C

## 星数曲线

```mermaid
xychart-beta
    title "vanshyadav1408/Omentir 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 58 --> 70
    line [59, 61, 62, 64, 63, 64, 65, 66, 68, 69, 69]
```

2026-12-04 59 → 2027-01-02 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ba47a95c7665` · [字段定义](../../DATASET.md)*
