# emailens/mcp

⭐ 11 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/emailens/mcp) · [官网](https://emailens.dev/mcp) · 组织维护

**让 AI 编码助手检查邮件兼容性的 MCP server**

面向 Claude Code、Cursor 等 agent 的 MCP server：对 HTML、MJML、Maizzle、React Email 邮件做 21 个邮件客户端的兼容性分析，提供预览、CSS 分析、质量审计（垃圾邮件评分、链接校验、无障碍、暗色模式等）、修复提示生成、版本 diff、域名送达能力检查与设计比对工具。本地工具离线运行、无需账号；截图与分享链接需 API key（托管服务，免费版每日 30 次预览）。以 npm 包分发，编译器（MJML 等）为可选 peer 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 21 个邮件客户端的兼容性分析与评分
- 支持 HTML/MJML/Maizzle/React Email，分析前先编译成最终 HTML
- 审计覆盖垃圾邮件评分、链接校验、无障碍、暗色模式与 Gmail 截断等
- findings 按属性聚合并携带源码位置，减少 token 消耗

## 适用场景

- 发送营销或事务邮件前让 agent 检查各客户端兼容性
- 对比邮件改版前后的评分与新增问题
- 检查域名的 SPF/DKIM/DMARC 送达配置
- 生成修复提示让 AI 直接改代码

## 场景标签

 · 领域:开发者工具/邮件测试

## 证据(README 行号)

> L12: MCP server for email compatibility analysis. Analyze, preview, diff, and fix emails across 21 email clients, plus c
> L18: Built on `@emailens/engine`. Also available as a GitHub Action.

## 星数曲线

```mermaid
xychart-beta
    title "emailens/mcp 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8e7a9d452269` · [字段定义](../../DATASET.md)*
