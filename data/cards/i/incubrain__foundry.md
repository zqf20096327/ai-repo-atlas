# incubrain/foundry

⭐ 80 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/incubrain/foundry) · [官网](https://foundry.incubrain.org) · 组织维护

**面向 AI 原生业务的营销站点 Nuxt 4 模板层**

Foundry 是一个以 Nuxt layer 形式发布的网站模板，作者通过 extends 引入即可获得营销站点骨架。两条主线：一是信号采集——站点内的访问事件、转化意图、客户端与服务端错误统一写入服务端环形缓冲区，外部消费者通过带鉴权的 cursor 拉取端点读取，本产品不含图表与仪表盘；二是 agent-readiness——默认提供 MCP 工具、llms.txt、原始 markdown 重定向与 SEO/OG 栈，访客按 human/agent/bot 服务端分类。隐私上不写 cookie、不存原始 IP，通过每日轮换盐生成访客哈希。内容以 YAML/markdown 编写，博客可选接入 Payload CMS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访问事件与错误日志统一为 SignalRow，服务端环形缓冲 + cursor 拉取
- 默认内建 MCP 工具（list-pages/get-page/what-changed）与 llms.txt 输出
- 无 cookie、无存储 ID 的隐私设计，盐每日轮换
- 提供 Convert 系列转化意图捕获组件与五类站点 schema playbook

## 适用场景

- 为 AI 原生产品快速搭建营销站点并部署
- 让站内容可被 agent 通过 MCP 工具与 llms.txt 读取
- 以自托管方式捕获访客意图信号并接入自有消费端

## 场景标签

 · 领域:Web 开发/建站模板

## 证据(README 行号)

> L13: The second pillar is **agent-readiness**. Agentic traffic is expected to dwarf human
> L14: traffic, so Foundry sites ship MCP tools, `llms.txt`, raw-markdown redirects, and a strong
> L115: |MCP tools|`list-pages`, `get-page`, `what-changed` — auto-registered from `server/mcp/tools/`, served by `@nuxtjs

## 星数曲线

```mermaid
xychart-beta
    title "incubrain/foundry 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 78 --> 81
    line [79, 80, 80]
```

2026-12-04 79 → 2027-01-02 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e89969cc1e40` · [字段定义](../../DATASET.md)*
