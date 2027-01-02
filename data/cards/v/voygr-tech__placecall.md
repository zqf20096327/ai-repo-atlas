# voygr-tech/placecall

⭐ 129 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 AI agent 提供打电话能力的 MCP 连接器与技能**

PlaceCall 是一个 MCP 连接器/插件/技能：agent 给出电话号码（或地点描述）与英文任务简报，它拨打美、英、加、澳等 35 国商家电话，处理订位、查询、报价， navigating IVR 与等待，返回结果标签、完整转写与录音（依国家法律），失败时返回原因。通过 Claude Code、Codex、Cursor 等 MCP 客户端经 OAuth 浏览器登录接入，或用 API key 调用；首次登录赠送免费额度。开发者来自前 Google Maps/Search 团队。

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

- 以 MCP server、Claude/Codex/Cursor 插件与 SKILL.md 技能多形态分发
- 输入地点描述可自动查找候选商家并撰写通话简报
- 返回通话结果标签、转写与录音，失败注明原因（占线/语音信箱/空号）
- 支持转人工：商家需要用户时回拨并由用户按 1 接入

## 适用场景

- 让 agent 代打电话订餐厅或牙医预约
- 向多家商家并发询价并汇总各自的答复
- 无法查到号码时按描述找到商家并致电

## 场景标签

 · 领域:AI agent 基础设施/语音通话服务

## 证据(README 行号)

> L3: PlaceCall MCP connector
> L73: The Claude Code, Codex and Cursor plugins carry the skill and the PlaceCall
> L74: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 121 --> 129
    line [123, 122, 123, 124, 125, 126, 127, 128, 128]
```

2026-12-03 123 → 2027-01-02 128（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `71d71a7e2260` · [字段定义](../../DATASET.md)*
