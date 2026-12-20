# vanshyadav1408/Omentir

⭐ 65 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/vanshyadav1408/Omentir) · [官网](https://omentir.com) · 个人维护

**自托管 LinkedIn 销售线索开发与自动触达工作区**

开源的 LinkedIn 触达与自动化工具，定位为 HeyReach 和 Gojiberry 的替代品：寻找合格线索、用 AI 撰写情境化触达消息、按人工节奏运行营销活动并处理回复。同一份代码支持托管云版本与自托管，通过 RUN_LOCALLY 切换关闭托管专属的认证、计费等模块。自托管需外部托管服务：Firebase/Firestore、生产环境下的 sticky 住宅代理、Gemini 或 Vertex AI 密钥、Typesafe 密钥（缺则跳过所有发现的线索），Anthropic 密钥用于消息撰写、评分与分类。Docker 为受支持路径，镜像内置 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 端点与 REST Agent API 从 Claude、ChatGPT、Grok、Cursor 等应用接入，无需分享 LinkedIn 密码
- 内置自有 LinkedIn 客户端，不再依赖 Unipile
- Docker 镜像支持 amd64 与 arm64，内置 Chromium 用于 LinkedIn 登录
- 内置调度器、dry-run 输出与自动化紧急停止开关

## 适用场景

- 自托管管理 LinkedIn 潜在客户开发与触达活动
- 让聊天或编码 agent 通过 MCP 调用线索查找与触达工具
- 通过 Steal Customers agent 输入竞品公司 URL 挖掘客户

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: It's an AI sales workspace for finding qualified LinkedIn prospects, drafting contextual outreach, running human-pac
> L133: 4. Create an Anthropic API key at `platform.claude.com` and set `CLAUDE_MODEL` (for example `claude-haiku-5-5`). C

## 星数曲线

```mermaid
xychart-beta
    title "vanshyadav1408/Omentir 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 54 --> 66
    line [55, 56, 59, 61, 62, 64, 63, 64, 65, 65]
```

2026-11-21 55 → 2026-12-20 65（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3f4587f0200f` · [字段定义](../../DATASET.md)*
