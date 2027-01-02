# built-for-devs/quiver

⭐ 35 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/built-for-devs/quiver) · [官网](https://quivergtm.dev) · 组织维护

**面向开发者营销团队的 AI 营销工作台**

开源的开发者营销团队工作区：将产品定位、目标受众、话术与证据以版本化上下文管理，并在 Strategy、Create、Feedback、Analyze、Optimize 等会话类型中复用这些上下文组装 prompt，由模型流式输出营销建议与内容。Web 应用与 MCP 客户端读写同一记录，提供本地 stdio 与远程 HTTP 两种 MCP 服务及公开 Content API 供自有站点拉取已发布内容。自托管需自备 Supabase 项目与 Anthropic API key；托管版源码不在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定位/受众/话术/证据的版本化上下文与变更恢复
- 五类 AI 营销会话（Strategy/Create/Feedback/Analyze/Optimize）
- 本地 stdio 与远程 HTTP MCP 服务，含只读工具允许清单
- 公开 Content API 输出 Markdown 与 SEO/Open Graph 字段

## 适用场景

- 维护开发者产品的定位与话术并做版本管理
- 基于团队真实上下文让 AI 起草营销活动与内容
- 通过 MCP 从外部 agent 读取或回写工作区记录
- 自建站点通过 Content API 拉取已发布内容

## 场景标签

`AI 写作` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Quiver is an open-source workspace for developer marketing teams. Keep your product positioning, audience, messaging
> L9: Run Quiver locally with **Node.js 24** (the version CI tests), npm, and a dedicated Supabase project with no Auth us
> L34: |Plan a campaign or draft content|Start a Strategy, Create, Feedback, Analyze, or Optimize session. Quiver assemble

## 星数曲线

```mermaid
xychart-beta
    title "built-for-devs/quiver 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-04 35 → 2027-01-02 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `912ad0747658` · [字段定义](../../DATASET.md)*
