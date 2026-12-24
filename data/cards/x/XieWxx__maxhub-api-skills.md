# XieWxx/maxhub-api-skills

⭐ 76 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/XieWxx/maxhub-api-skills) · [官网](https://www.aconfig.cn) · 组织维护 · 中文 README

**让 AI Agent 通过 MCP 查询 19 个平台数据的技能集**

MaxHub Skills 是一组遵循 Agent Skills / MCP 标准的技能目录，覆盖小红书、抖音、TikTok、B站、微博、知乎、YouTube、Instagram、LinkedIn 等 19 个平台、共 866 个 API 端点，供 AI Agent 通过自然语言查询视频、笔记、用户、评论、商品等公开数据。所有技能共用一个 maxhub MCP 服务与一个 MAXHUB_API_KEY，密钥需到 MaxHub 官网注册获取，额度与计费以官网说明为准。项目提供数据使用政策、合规审查清单，声明未获平台官方授权，抖音/TikTok 高风险端点已移除，合规责任由使用者承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个平台 Skill、866 个端点，一个 MAXHUB_API_KEY 打通全部平台
- 遵循 Agent Skills / MCP 标准，支持 Claude Code、Cursor、Codex、OpenClaw 等客户端
- 每个技能含 COMPLIANCE_GATE.md 与 risk_rules.yaml 做查询前权限、范围和预算核对
- 提供 Python 校验脚本与每个平台 20 条待测用例

## 适用场景

- 做内容选题时让 Agent 查平台热榜和热门视频
- 竞品分析与选品调研时采集公开笔记和评论数据
- 运营复盘时汇总账号与作品数据

## 场景标签

`网页抓取` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: |🧠 **AI 原生**|遵循 Agent Skills 标准，渐进式加载，语义路由|
> L48: 19 个 Skill 共用一个 `maxhub` 服务，配置一次即可。以下示例适用于支持 `servers` 和 `streamableHttp` 的客户端。已有其他服务时，仅合并 `servers.maxhub`，保留原有配置。
> L194: 支持遵循 Agent Skills / MCP 标准的主流 Agent（如 Claude Code、Cursor、Codex、OpenClaw 等），安装方式见上方「快速开始」。也可以在 SkillHub 上查看和安装作者发布的

## 星数曲线

```mermaid
xychart-beta
    title "XieWxx/maxhub-api-skills 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 67 --> 77
    line [68, 69, 70, 71, 72, 73, 75, 76, 76]
```

2026-11-25 68 → 2026-12-24 76（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `385ecb9f33b8` · [字段定义](../../DATASET.md)*
