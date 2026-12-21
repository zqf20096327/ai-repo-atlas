# martidu4/honey-ai

⭐ 18 · JavaScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/martidu4/honey-ai) · 个人维护

**本地 LLM 驱动的多协议 AI 蜜罐，用于诱捕与溯源攻击者**

单一 Node.js 服务覆盖 17 种协议的蜜罐：SSH/HTTP/FTP/Telnet/SMTP/MySQL/Redis/Git/VNC/RDP/MSSQL/SNMP 等，通过 Ollama 本地模型读取攻击载荷动态生成伪造响应（假数据库转储、假 shell、假敏感文件），配合 canary tokens、tarpit 重定向、GZIP bombs 增强诱捕，并自动向 5 个威胁情报平台上报攻击者 IP，内置本地管理面板与 Telegram 告警。按 IP 会话预算与并发门控控制 LLM 推理开销。要求 Node.js ≥20 与 pnpm（强制拒绝 npm/yarn），可用 Docker 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种协议蜜罐 + 被动端口扫描/Samba 日志监测
- 本地 LLM 按攻击载荷动态生成欺骗内容（Ollama 或任意 OpenAI 兼容 API）
- canary token 文件系统与 Endlessh tarpit 重定向脚本
- 自动上报 AbuseIPDB/OTX/DShield/Blocklist.de/VirusTotal 并支持 Telegram 实时告警

## 适用场景

- 在专用 VPS 或树莓派上部署诱捕服务收集攻击情报
- 替换多个独立蜜罐组件为单一服务统一管理
- 通过假凭证 canary token 检测凭证泄露
- 诱捕已被入侵的 AI 编码助手（诱饵 MCP 服务器）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: HoneyAI is a **proactive, AI-driven honeypot** that intercepts attackers across every common protocol and responds 
> L34: |🤖 **MCP Server**|Decoy Model Context Protocol (MCP) server on port `8000` to trap compromised AI assistants (Curso
> L56: |🤖 **Any LLM**|Works with Ollama (local) or any OpenAI-compatible API|

## 星数曲线

```mermaid
xychart-beta
    title "martidu4/honey-ai 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `57560657dd22` · [字段定义](../../DATASET.md)*
