# XieWxx/maxhub-api-skills

⭐ 76 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/XieWxx/maxhub-api-skills) · [官网](https://www.aconfig.cn) · 个人维护 · 中文 README

**让 AI Agent 查询 47 个平台数据的 Skill 与 MCP 接入集**

面向 AI Agent 的平台数据查询技能集合：收录 49 个 Skill，覆盖小红书、抖音、TikTok、B 站等 47 个平台共 619 个 V2 标准接口，分为社媒、短视频、影视短剧、电商、应用商店、商业金融等类别。接入方式有三种：Skill 目录安装（统一总入口或按平台单装）、MCP 客户端配置（Claude Desktop/Cursor 等）、HTTP API 直调。采用薄壳动态发现架构，接口路径与参数运行时通过 MCP 或公开目录实时发现。正式调用需在官网控制台创建密钥，新用户赠体验积分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 49 个 Skill 覆盖 47 个平台、619 个 V2 标准接口
- MCP 原生接入 Claude Desktop、Cursor、Codex、OpenClaw、Windsurf 等客户端
- 薄壳动态发现：服务端新增接口无需更新本地 Skill
- 免 Key 可浏览接口目录，正式调用需控制台创建密钥

## 适用场景

- 在 Claude Desktop 等 MCP 客户端里让 Agent 直接查询社媒与电商数据
- 在自己的后端脚本中通过 HTTP API 集成平台数据检索
- 给 AI Agent 按需安装单个平台的数据查询 Skill

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **让 AI Agent 直接查询小红书、抖音、TikTok、B 站等主流平台数据**
> L22: |🔌 **MCP 原生接入**|通过 `https://www.aconfig.cn/mcp` 接入 Claude Desktop、Cursor、Codex、OpenClaw、Windsurf 等 MCP 客户端。|
> L72: `main` 分支为 **V2 薄壳动态发现架构**：Skill 内不再硬编码任何 `/api/v1/*` 静态路径，所有接口路径、参数与单价均在运行时通过 **MaxHub MCP**（`maxhub_list_endpoint

## 星数曲线

```mermaid
xychart-beta
    title "XieWxx/maxhub-api-skills 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 67 --> 77
    line [68, 69, 70, 71, 72, 73, 75, 76, 76]
```

2026-11-27 68 → 2026-12-26 76（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9baa29196e74` · [字段定义](../../DATASET.md)*
