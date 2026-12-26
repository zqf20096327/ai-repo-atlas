# martidu4/honey-ai

⭐ 19 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/martidu4/honey-ai) · 个人维护

**安全团队用本地 LLM 生成动态诱骗内容的全协议蜜罐**

基于 Node.js 的蜜罐服务，单进程覆盖 SSH、HTTP、FTP、Telnet、SMTP、MySQL、Redis、Git、VNC、RDP、MCP 等协议，通过 Ollama 本地 LLM 读取攻击者载荷并生成定制化诱骗响应（假数据库转储、假 shell、假敏感文件）。附带 canary tokens 蜜罐文件系统、tarpit、GZIP 炸弹、向 4 个威胁情报平台与 VirusTotal 的自动上报、Telegram 通知及本地管理面板。需 Node.js ≥20 与 pnpm（通过 preinstall 钩子阻止 npm/yarn），支持 Docker Compose 部署与外置 LLM 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Node.js 进程运行 11+ 协议蜜罐，默认替换 Cowrie/Galah/OpenCanary/Endlessh
- 本地 LLM（Ollama 或任意 OpenAI 兼容 API）按攻击载荷动态生成诱骗内容
- 按 IP 会话预算与并发门控限制 LLM 推理，防止 CPU 被滥用
- 攻击 IP 自动上报 AbuseIPDB/OTX/DShield/Blocklist.de，样本送 VirusTotal

## 适用场景

- 在企业服务器上部署多协议诱捕环境并收集攻击者行为
- 用 canary token 检测凭据泄露后的横向移动
- 将攻击者 IP 自动上报威胁情报平台
- 在树莓派等低功耗设备上运行轻量蜜罐，LLM 放在独立机器上

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: HoneyAI is a **proactive, AI-driven honeypot** that intercepts attackers across every common protocol and responds 
> L22: Instead of static responses, the AI **reads the attacker's payload** and generates tailored traps:
> L58: |🤖 **Any LLM**|Works with Ollama (local) or any OpenAI-compatible API|

## 星数曲线

```mermaid
xychart-beta
    title "martidu4/honey-ai 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6a2a89639f5f` · [字段定义](../../DATASET.md)*
