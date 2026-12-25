# XieWxx/maxhub-api-skills

⭐ 76 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/XieWxx/maxhub-api-skills) · [官网](https://www.aconfig.cn) · 组织维护 · 中文 README

**让 AI Agent 通过 MCP 查询 19 个平台数据的技能集**

一套遵循 Agent Skills / MCP 标准的技能集，含 19 个平台 Skill 与 866 个 API 端点，覆盖视频、用户、搜索、直播、评论、创作者等场景。各平台 Skill 可独立安装，共用一个 `maxhub` MCP 服务和 `MAXHUB_API_KEY`；免 Key 可连接查看接口列表，拉取真实数据需到 MaxHub 官网注册获取 Key。数据经由第三方服务 MaxHub API 获取，README 声明未获各平台官方授权，内置合规检查文件与风险规则，查询前核对权限、范围和预算。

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

- 19 个平台 Skill、866 个端点，一套 API Key 打通所有平台
- 提供 MCP 一键配置（Claude Code 一行命令、Cursor/TRAE 的 mcp.json）
- 内置合规检查清单、风险规则与端点白名单，高风险端点已移除
- 提供 Python 验证脚本与模拟响应的离线测试

## 适用场景

- 让 Agent 查小红书笔记、用户、评论、商品数据做选品调研
- 分析抖音/B站热门视频与评论区反馈，辅助内容选题
- 对微博、知乎等平台做竞品与舆情数据整理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26: |🧠 **AI 原生**|遵循 Agent Skills 标准，渐进式加载，语义路由|
> L49: 19 个 Skill 共用一个 `maxhub` 服务（`https://www.aconfig.cn/mcp`），**免 API Key 即可直接连接探索全平台接口列表**；需要拉取真实数据时，前往 MaxHub 注册页 获取 

## 星数曲线

```mermaid
xychart-beta
    title "XieWxx/maxhub-api-skills 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 67 --> 77
    line [68, 69, 70, 71, 72, 73, 75, 76, 76]
```

2026-11-26 68 → 2026-12-25 76（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f1a15a240f0b` · [字段定义](../../DATASET.md)*
