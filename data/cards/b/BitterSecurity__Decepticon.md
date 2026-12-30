# BitterSecurity/Decepticon

⭐ 30,125 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**给红队人员的自主渗透测试 AI Agent**

Decepticon 是一个面向红队场景的自主 Agent，按杀伤链阶段组织 16 个专项 agent，执行侦察、利用、提权、横向移动、C2 等攻击链。所有命令在专用 Kali Linux 沙箱（sandbox-net）内经 tmux 持久会话运行，与管理层网络分离；采用 LiteLLM、PostgreSQL、Neo4j、LangGraph 组成常驻平面，专项负载按需启动。提供终端 CLI、MCP server 供 Claude Code/Codex 接入，以及 PyPI 客户端 SDK；模型经分级回退链配置。桌面应用与移动应用未发布。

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

- 16 个按杀伤链阶段组织的专项 agent，每个目标使用独立上下文窗口
- 命令在 Kali Linux 沙箱内经 tmux 持久会话运行，支持交互式工具提示检测
- 分级 provider 回退链：eco/max/test 三档模型配置
- 提供 CLI、MCP server 与 pip 客户端 SDK 三种使用形式

## 适用场景

- 在 operator 批准目标与 RoE 后执行自主红队攻击链
- 通过 Claude Code 或 Codex 的 MCP 接入调用 Decepticon 能力
- 基于 SDK 构建自定义编排器或研究集成

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L250: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L262: **Hardened sandbox isolation.** All commands run inside a Kali Linux sandbox on a dedicated operational network (`
> L276: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4657 --> 32440
    line [6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560, 23903, 24298, 25796, 30125]
```

2026-12-01 6,972 → 2026-12-30 30,125（+23,153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d20e54ddeca0` · [字段定义](../../DATASET.md)*
