# BitterSecurity/Decepticon

⭐ 33,093 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队/渗透测试人员的自主攻击链 AI agent**

Bitter Security 维护的开源 AI 红队 agent，通过 CLI（终端界面加 Docker Compose 服务栈）运行，执行授权渗透测试中的侦察、利用、提权、横向移动、C2 等攻击链；交互式 shell 保持在 tmux 中（msfconsole、sliver-client、evil-winrm），命令在隔离的 Kali Linux 沙箱网络中运行，含知识图谱攻击链工具（Neo4j 可选）。通过 MCP server 可被 Claude Code/Codex 调用，也提供 Python SDK（pip）。仅限获得系统所有者书面授权时使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 执行完整攻击链：侦察、利用、提权、横向移动、C2
- tmux 保持 msfconsole/sliver-client/evil-winrm 交互式 shell
- Kali Linux 隔离沙箱网络与基于授权范围的 OpenShell 网络策略
- 多专业 agent 分工（编排/评估/研究/域专家），支持 Ollama 本地模型与多提供商降级

## 适用场景

- 在书面授权下执行红队渗透测试攻击链
- 让 Claude Code/Codex 通过 MCP 调用红队能力
- 用 pip SDK 构建自定义编排器或研究集成
- 基于知识图谱分析攻击链（neo4j 扩展）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L111: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L137: Bitter Security maintains Decepticon as an open-source AI agent for authorized penetration testing and red teaming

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b7a92eaed185` · [字段定义](../../DATASET.md)*
