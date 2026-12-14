# GetStream/Agents

⭐ 8,241 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/GetStream/Agents) · [官网](https://getstream.io/agents/) · 组织维护

**Go 后端框架：构建文本/语音/视频 AI Agent 应用**

Stream Agents 是用 Go 编写的 Agent 后端，通过文件夹结构加 YAML 定义 Agent，配套多语言后端 SDK（Python/Go/Node/Ruby/PHP/.NET/Rust）与客户端 SDK（Swift/Kotlin/React/Flutter 等）。内置知识索引、工具调用、MCP、Slack/WhatsApp 等连接器、电话、沙箱、记忆与会话持久化。提供路由与成本控制便于切换底层模型，支持自托管或使用托管版（含免费额度与计费表）。声明 HIPAA/SOC 2/ISO 27001 合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件夹结构 + YAML 定义 Agent，多语言 SDK 接入
- 内置 LLM/STT 路由、知识、记忆、会话持久化与沙箱
- 连接器覆盖 Slack/WhatsApp/Notion/Salesforce 等，支持 MCP
- 成本控制：token 统计、标签追踪与日/周/月支出限额

## 适用场景

- 为应用添加聊天、语音与视频 Agent 能力
- 在合规要求下自托管并控制可访问 PHI 的模型供应商
- 用模拟来电与监控在上线前捕获 Agent 回归
- 给支持/客服场景搭建带知识库的 Agent（如内置 ask AI 案例）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Stream Agents is a Go backend for building text, voice and video agents.
> L14: 3. All the components you need are integrated with sensible defaults. (Guardrails, Knowledge, Routing, Connectors, 
> L216: * Agent frameworks: Eve, AI SDK, LangChain

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/Agents 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 8213 --> 8243
    line [8215, 8216, 8218, 8220, 8223, 8227, 8228, 8225, 8226, 8224, 8227, 8226, 8228, 8229, 8238, 8240, 8241, 8241]
```

2026-11-18 8,215 → 2026-12-14 8,241（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c858eb95ecac` · [字段定义](../../DATASET.md)*
