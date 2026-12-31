# getosmo/osmo-ai-plugins

⭐ 15 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/getosmo/osmo-ai-plugins) · [官网](https://getosmo.app/ai-calls/mcp-phone-calls-for-agents) · 组织维护

**让 ChatGPT、Claude 等 AI 代打真实电话并提供 AI 电话前台的 MCP 服务**

OsmO 通过托管的 MCP 服务器（Streamable HTTP + OAuth）为 ChatGPT、Claude、Cursor、Codex、Gemini CLI、Grok 等 MCP 客户端提供两项能力：一是代打真实电话，返回结果、摘要、录音与转录；二是 AI 电话前台，接听用户号码来电、筛选骚扰、记录留言与预约。本机无需安装或运行任何程序，浏览器中用手机号和一次性码登录，无 API key。新用户获 50 免费额度，每通接通电话计 3 额度；来电筛选与联系人同步需移动 App 计划。语音支持英语、西班牙语、印地语，不能拨打紧急电话或发送短信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 MCP 服务器，本机无需安装运行，手机号+一次性码登录，无 API key
- 代拨真实电话并回报结果、摘要、录音链接与转录，单次最多并发 5 通
- AI 电话前台：接听来电、筛选骚扰、记录留言与预订，支持 VIP/黑名单规则
- 在 Claude 与 ChatGPT 中以实时呼叫卡片展示通话状态与录音

## 适用场景

- 让 AI 打电话问药店营业时间、商店库存或改约牙医预约
- 拨打航空公司客服电话并穿过语音菜单咨询退款
- 用 AI 前台接听自己的号码、筛掉骚扰电话并代为记录预订
- 一次让 AI 同时给多家餐厅打电话订位

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L98: There is nothing to install or run on your machine. Your AI app connects to OsmO's hosted MCP server.
> L103: Every app uses the same server URL: **`https://api.getosmo.app/mcp`** (Streamable HTTP, OAuth).

## 星数曲线

```mermaid
xychart-beta
    title "getosmo/osmo-ai-plugins 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 15]
```

2026-12-01 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `abb07d5dc7b2` · [字段定义](../../DATASET.md)*
