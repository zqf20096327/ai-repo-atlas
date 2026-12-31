# initMAX/Zabbix-UI-Widgets-chataiMAX

⭐ 13 · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/initMAX/Zabbix-UI-Widgets-chataiMAX) · [官网](https://www.initmax.com/product/chataimax/) · 组织维护

**Zabbix 仪表盘 AI 聊天小部件，带监控上下文**

chataiMAX 是 Zabbix 前端的 AI 聊天小部件，让运维人员在仪表盘内直接向 AI 提问基础设施问题。核心机制：管理员集中配置 API 密钥并按全体/用户组/个人设置可见范围，请求经 Zabbix 服务器代理，密钥不下发到浏览器。FREE 版支持 OpenAI 最新模型、流式回答、托管密钥；PRO 版增加 Gemini/Claude、自定义 OpenAI 兼容端点、MCP 查询实时监控数据、附件、会话持久化与全局配置。分发为 GPG 签名 deb/rpm 与 Alpine apk 包，FREE 为 AGPLv3，PRO 为商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天嵌入 Zabbix 仪表盘，密钥服务器代理、不经浏览器
- 管理员托管 API 密钥，按用户组/个人设置可见范围
- PRO 通过 MCP 工具查询实时 Zabbix 监控数据
- 支持 27 种 Zabbix 界面语言与 HA 部署

## 适用场景

- 值班时在仪表盘旁询问触发器含义或排查思路
- 把已解决事件生成运维手册（runbook）初稿
- 企业集中管理 AI 密钥并统一团队模型配置

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  An AI chat widget for Zabbix dashboards.
> L8: Ask about your infrastructure without leaving the board - a server-proxied chat with OpenAI, Gemini, Claude or your 
> L99: |AI chat on the dashboard (server-proxied, key never in browser)|✅|✅|

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/Zabbix-UI-Widgets-chataiMAX 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-30 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `00b457097da1` · [字段定义](../../DATASET.md)*
