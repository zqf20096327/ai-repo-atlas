# deviationlab/deviantly-mcp

⭐ 4 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/deviationlab/deviantly-mcp) · [官网](https://deviantly.ai) · 组织维护

**Deviantly 官方 MCP 服务器：让 AI 助手接入 TikTok Shop 电商调研数据**

Deviantly 的官方托管远程 MCP 服务器（streamable-http），无需本地安装与 API key；本仓库仅含设置指南、MCP Registry 清单与 agent skills，不含服务器源码。接入后 AI 客户端可调用 13 个工具，读取 TikTok Shop 选品趋势、dropshipping 产品、POD 创意、细分市场饱和度、爆款视频 hook 与创作者分析数据；所有工具仅读取数据（除 submit_feedback）。需 Deviantly 账号，用量消耗按套餐计的 credits。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管远程 MCP 服务器，浏览器登录即用，无需本地安装或 API key
- 13 个工具：趋势选品、饱和度雷达、30 天趋势轨迹、6–72h 爆发尖峰检测等
- skills 文件夹提供 6 份即用型调研 playbook（趋势雷达、POD 选品、niche-check 等）
- 数据侧仅读取；销量与收入为估算值

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端帮我找上升期的 TikTok Shop 宠物用品并对比竞店
- 开店前评估某个 dropshipping 细分市场是否过饱和
- 挑选 POD 的 T 恤/卫衣节日创意并验证购买意向
- 投放前核查 TikTok 创作者粉丝量、平均播放与互动率

## 场景标签

 · 领域:电子商务/市场调研

## 证据(README 行号)

> L11: Official Model Context Protocol (MCP) server for **Deviantly**. Connect your AI assistant to live **TikTok Shop pro
> L13: This is a hosted remote MCP server (`streamable-http`): nothing to install locally, no API key to copy. This reposi

## 星数曲线

```mermaid
xychart-beta
    title "deviationlab/deviantly-mcp 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3b57a9258173` · [字段定义](../../DATASET.md)*
