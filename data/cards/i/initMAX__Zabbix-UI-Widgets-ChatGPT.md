# initMAX/Zabbix-UI-Widgets-ChatGPT

⭐ 13 · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/initMAX/Zabbix-UI-Widgets-ChatGPT) · [官网](https://www.initmax.com/product/chatgpt/) · 组织维护

**Zabbix 仪表盘 AI 聊天小组件：在监控面板内直接向 LLM 提问**

嵌入 Zabbix 仪表盘的 AI 聊天小组件，面向运维/值班人员，可在面板内询问基础设施问题而无需切换窗口。请求由 Zabbix 服务器端代理，API key 由管理员统一配置并设可见范围，密钥不进入浏览器。FREE 版提供 OpenAI 最新支持模型聊天、流式 markdown 回答、27 种语言本地化与 HA 支持；PRO 版增加多 provider（Gemini/Claude/自定义 OpenAI 兼容端点）、模型选择、参数调优、MCP 工具查询实时监控数据、附件等。以 GPG 签名的 deb/rpm/apk 与 ZIP 发布，支持 Zabbix 6.0–8.0、PHP 7.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端代理聊天，API key 不进入浏览器，管理员可按团队设置可见范围
- PRO 支持 OpenAI/Gemini/Claude 及任意 OpenAI 兼容端点（Ollama、vLLM）
- PRO 通过 MCP 工具让模型查询实时 Zabbix 监控数据
- FREE/PRO 均以 GPG/RSA 签名的 deb/rpm/apk 包发布，支持 Zabbix 6.0–8.0

## 适用场景

- 值班时在仪表盘旁直接询问触发器含义或排查方法
- 管理员集中托管 API token 并按用户组控制可见性
- 把已解决的事件转为运行手册初稿
- 让模型通过 MCP 查询实时监控数据辅助故障定位

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  An AI chat widget for Zabbix dashboards.
> L8: Ask about your infrastructure without leaving the board - a server-proxied chat with OpenAI, Gemini, Claude or your 

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/Zabbix-UI-Widgets-ChatGPT 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `68ea2827b56f` · [字段定义](../../DATASET.md)*
