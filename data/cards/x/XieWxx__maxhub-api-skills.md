# XieWxx/maxhub-api-skills

⭐ 78 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/XieWxx/maxhub-api-skills) · [官网](https://www.aconfig.cn) · 个人维护 · 中文 README

**让 AI Agent 通过 Skill/MCP 查询 47 个平台数据的接口技能集**

为 AI Agent 提供数据查询能力的 Skill 与 MCP 服务集合：49 个 Skill 覆盖小红书、抖音、TikTok、B站、电商、应用商店、金融行情等 47 个平台，底层为 619 个 V2 标准接口。采用薄壳动态发现架构，接口路径、参数与单价在运行时通过 MCP 或公开 HTTP 目录实时获取，服务端新增接口无需更新本地 Skill。接入方式有三种：Skill 装入支持 Skill 的 Agent、MCP 配置接入 Claude Desktop 等客户端、程序内直接调用 HTTP API；正式调用需在控制台注册 mh_sk_xxx 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 49 个 Skill 覆盖 47 个平台、619 个 V2 标准接口
- MCP 原生接入 Claude Desktop、Cursor、Codex、OpenClaw、Windsurf 等客户端
- 薄壳动态发现：接口路径与参数运行时获取，新增接口自动生效
- 免 Key 可先调用 maxhub_list_endpoints 浏览接口目录

## 适用场景

- 在支持 Skill 的 Agent 中检索小红书、抖音、B站等平台的内容与评论数据
- 通过 MCP 客户端动态发现并调用电商、金融行情等接口
- 在自己的后端程序中直接集成 HTTP API 做数据采集

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **让 AI Agent 直接查询小红书、抖音、TikTok、B 站等主流平台数据**
> L22: |🔌 **MCP 原生接入**|通过 `https://www.aconfig.cn/mcp` 接入 Claude Desktop、Cursor、Codex、OpenClaw、Windsurf 等 MCP 客户端。|
> L53: |**② MCP（推荐）**|在 MCP 客户端中动态发现并调用全部接口，新增接口自动生效|`https://www.aconfig.cn/mcp`，配置见上方「快速开始」|

## 星数曲线

```mermaid
xychart-beta
    title "XieWxx/maxhub-api-skills 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 79
    line [70, 71, 72, 73, 75, 76, 77, 78, 78]
```

2026-12-03 70 → 2027-01-02 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e48e9ae237af` · [字段定义](../../DATASET.md)*
