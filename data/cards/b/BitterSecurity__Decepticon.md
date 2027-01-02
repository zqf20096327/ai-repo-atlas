# BitterSecurity/Decepticon

⭐ 34,067 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**为授权红队/渗透测试团队执行自主攻击链的 AI agent**

Bitter Security 维护的开源自主红队 agent，面向授权渗透测试与红队场景。执行侦察、利用、提权、横向移动、C2 等攻击链；以终端 CLI 为支持的开源界面（旧版 Web 仪表盘已停止支持），命令在隔离的 Kali Linux 沙箱网络中运行，并可持久化 msfconsole、sliver-client、evil-winrm 等交互会话。经 Docker Compose 运行，提供 PyPI SDK、MCP 服务器接入编码 agent，按 eco/max/test 配置分级调度多提供商模型并支持本地 Ollama。使用需系统所有者书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行侦察→利用→提权→横向移动→C2 的真实攻击链
- 隔离沙箱：命令在独立网络的 Kali Linux 中运行
- MCP 服务器可注册到 Claude Code/Codex，并提供 PyPI SDK
- 模型分 tier 调度，支持多托管提供商与 Ollama 本地模型

## 适用场景

- 授权红队演练中执行端到端攻击链
- 渗透测试中驱动 msfconsole/sliver 等交互工具并自动应答提示
- 通过 MCP 在编码 agent 中调用其测试能力
- 以 Python SDK 构建自定义编排或研究集成

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L124: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L73:  Works with Anthropic, OpenAI, Google Gemini, DeepSeek, xAI, Mistral, MiniMax, OpenRouter, Nvidia NIM and Ollama

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4540 --> 35688
    line [7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560, 23903, 24298, 25796, 30125, 31912, 33093, 33093]
```

2026-12-04 7,135 → 2027-01-02 33,093（+25,958）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f129a3f80a36` · [字段定义](../../DATASET.md)*
