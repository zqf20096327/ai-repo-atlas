# AtlasOmnia/hermes-tool-router

⭐ 160 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AtlasOmnia/hermes-tool-router) · [官网](https://hermesagenttools.com/) · 个人维护

**为 Hermes Agent 提供确定性工具路由的插件：缩小每轮发送给模型的工具列表**

AtlasOmnia Hermes Agent 工具集中的一个插件，控制每次聊天发送给模型的工具清单：用户可用预设（preset）指定聊天可用的工具集，或开启可选的自动路由，用首轮提示词收窄工具列表并可在后续轮次恢复；支持斜杠命令、config.yaml 与 presets.yaml 配置、每聊天状态持久化、越权工具调用拦截。路由确定性规则失败时 fail-open 发送全量工具；可选接入 OpenRouter 快速分类器提升首轮路由质量。声明 0.3.0 为实验版本，建议在独立 Hermes 配置文件上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每聊天工具预设，状态持久化并随上下文压缩保留
- 首轮自动路由：确定性意图分类收窄工具面，支持单调恢复与会话粘性
- fail-open 设计：分类器不可用/超时/低置信时回退全量工具面
- 可选 OpenRouter 分类器，路由不可用时立即本地回退

## 适用场景

- 减少 Agent 首轮请求中发送的工具定义 token 量
- 为不同聊天固定可用的工具集（如 coding/daily）
- 阻止模型调用预设之外的工具并提示切换方式

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Hermes Tool Router
> L13: A **preset** sets the tool list for one chat. **Automatic routing** is optional: it uses the first prompt to narrow
> L121: - **First-turn routing:** deterministic intent classification narrows the live tool surface before the first provi

## 星数曲线

```mermaid
xychart-beta
    title "AtlasOmnia/hermes-tool-router 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 145 --> 160
    line [146, 150, 151, 152, 156, 159, 159]
```

2026-12-03 146 → 2027-01-02 159（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `baaf2b7fde71` · [字段定义](../../DATASET.md)*
