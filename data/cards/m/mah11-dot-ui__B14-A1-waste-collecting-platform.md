# mah11-dot-ui/B14-A1-waste-collecting-platform

⭐ 76 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/mah11-dot-ui/B14-A1-waste-collecting-platform) · [官网](https://waste-collecting-platform-client.vercel.app) · 个人维护

**面向家庭/企业的垃圾分类回收预约与运营管理平台**

Next.js + Express + MongoDB 的全栈垃圾回收平台，按客户、操作员、管理员三种角色提供各自的仪表盘与请求队列；预约-审批-排期-称重-计费-回收记录走 7 状态工作流，费用固定由服务端按实际重量×单价计算。支付支持内置 demo 网关与 SSLCommerz 托管结账，均经服务端签名/回调验证并防重复交易。AI 部分为全站浮动聊天组件 EcoBot，配置 GEMINI_API_KEY 后由 Gemini 回答，否则使用内置知识兜底。提供 Vercel 部署的在线演示与种子账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三角色（客户/操作员/管理员）仪表盘与 7 状态请求工作流
- 服务端创建支付会话并签名验证，防重复交易、支持失败重试
- EcoBot 聊天助手：配置 Gemini API key 后接入，无 key 时内置知识兜底
- 内置嵌入版 MongoDB（mongodb-memory-server），本地无需安装 MongoDB

## 适用场景

- 家庭或企业在线预约垃圾上门回收并跟踪请求状态
- 运营方排期取件、记录实际重量与回收明细
- 管理员管理品类、服务区域、操作员并查看平台分析图表

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A complete full-stack platform that lets **households and businesses request waste collection**, lets **operators ma
> L28: |**AI assistant**|EcoBot chat widget powered by Gemini when configured, with a built-in knowledge fallback|
> L117: `EcoBot` (floating chat on every page) calls `POST /api/ai/chat`. When `GEMINI_API_KEY` is set in `server/.env`, a

## 星数曲线

```mermaid
xychart-beta
    title "mah11-dot-ui/B14-A1-waste-collecting-platform 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 47
    line [13, 30, 34, 38, 40, 44, 44]
```

2026-12-26 13 → 2027-01-02 44（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69d77c4e957b` · [字段定义](../../DATASET.md)*
