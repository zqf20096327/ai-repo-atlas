# causa-prima-ai/scribo

⭐ 18 · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/causa-prima-ai/scribo) · [官网](https://scribo.causaprima.ai) · 组织维护

**对话式生成 EN 16931 合规电子发票，面向企业财务**

Scribo 是一个电子发票生成工具：用户用自然语言描述发票内容，工具生成结构化草稿，输出符合 EN 16931 的 PDF（内嵌 XML），生成时经 Invopop 托管的校验器验证，未通过校验的输出不返回用户。当前支持德国 ZUGFeRD（B2B）、XRechnung（B2G）和美国普通 PDF，法国、西班牙等格式标注为即将支持。提供 skill、MCP server、CLI、HTTP API 与 web app 五种使用面，共享同一后端。免费使用，需发送者邮箱验证；许可证为专有（UNLICENSED）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成 EN 16931 合规发票（ZUGFeRD、XRechnung），生成时经校验器验证
- 五种使用面：skill、MCP server、CLI、HTTP API、web app，同一后端
- MCP 端点可接入 Claude Desktop、Cursor、Cline 等客户端
- 免注册，仅凭发送者邮箱 6 位验证码即可开具

## 适用场景

- 为德国 B2B/B2G 交易生成 ZUGFeRD/XRechnung 发票
- 让 AI 助手通过 MCP 或 skill 代为创建并发送发票
- 在脚本或 CI 中通过 CLI 与 sysexits 退出码批量开具发票
- 在浏览器中快速生成一次性 PDF 发票

## 场景标签

 · 领域:企业财务/电子发票

## 证据(README 行号)

> L10: Scribo is a free, conversational e-invoicing tool. Describe an invoice in plain language — "bill Acme GmbH €2,400 f
> L33: |**Skill**|Claude, ChatGPT & Codex|A lightweight skill you add once — works across Claude Code, Claude.ai, Claude D
> L35: |**CLI**|Terminals, scripts & CI|The official npm package (`npm i -g @causaprima/scribo-cli`). `scribo create …` wr
> L105: Proprietary — `UNLICENSED`. © Causa Prima Germany GmbH. All rights reserved. Distributed for use against the publi

## 星数曲线

```mermaid
xychart-beta
    title "causa-prima-ai/scribo 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `de588f18ea26` · [字段定义](../../DATASET.md)*
