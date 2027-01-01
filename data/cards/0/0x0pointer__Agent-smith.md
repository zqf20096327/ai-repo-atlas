# 0x0pointer/Agent-smith

⭐ 174 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/0x0pointer/Agent-smith) · [官网](https://discord.gg/Pg6gBbr2Vj) · 个人维护

**开源 AI 渗透测试 agent 平台：编排 50+ 容器化工具执行扫描**

agent-smith 是一个面向授权渗透测试的 agent 平台：编排 50+ 个 Docker 容器化工具（nmap、nuclei、ffuf、Kali、Metasploit、MobSF、garak 等，经 8 个 MCP 工具驱动）与 36 个可自链的技能，覆盖侦察到报告的完整测试流程。支持黑盒/白盒扫描、四档深度、并行扫描、人工实时干预或完全自主运行，产出 Markdown/CSV/JSON/PDF 交付物。运行需 Docker Desktop、Poetry 与一个 LLM 客户端，建议在隔离的一次性 VM 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个自链技能覆盖 Web、API、云、Active Directory、移动、OSINT、AI/LLM 红队等
- 50+ 工具以 Docker 容器沙箱运行，经 8 个 MCP 工具驱动
- Web 仪表盘与终端两种操作方式，支持并行扫描
- 语音红队桥：经 Twilio 对会话式语音机器人执行电话通道红队测试

## 适用场景

- 对自己拥有或获书面授权的系统执行自动化渗透测试
- 通过仪表盘向导启动扫描并实时查看按严重度分组的发现
- 对语音机器人做基于电话通道的红队测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The pentest framework built for the tester who wants to think, not babysit.**
> L51: - **36 skills that chain themselves.** Web, API, business logic, AI/LLM red-teaming, cloud, Active Directory, netwo
> L58: - **Sandboxed tools.** Every scanner runs in a Docker container: 50+ tools across nmap, nuclei, ffuf, Kali, Metaspl

## 星数曲线

```mermaid
xychart-beta
    title "0x0pointer/Agent-smith 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 159 --> 175
    line [160, 161, 162, 166, 167, 168, 169, 171, 172, 173, 174, 174]
```

2026-12-03 160 → 2027-01-01 174（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1a4fe8717e4a` · [字段定义](../../DATASET.md)*
