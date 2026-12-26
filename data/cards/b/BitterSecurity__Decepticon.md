# BitterSecurity/Decepticon

⭐ 23,903 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**自主红队渗透 Agent：执行侦察到 C2 的攻击链**

以终端 CLI 与 Docker Compose 栈发布的开源自主红队 Agent：按杀伤链阶段组织 16 个专项 Agent，执行侦察、利用、提权、横向移动与 C2 等攻击链；所有命令在 Kali Linux 沙箱的持久 tmux 会话中运行，管理面与沙箱面分离为两个 Docker 网络。启动流程包含 onboarding 向导配置 Provider 与 API key，支持 Plan 模式、会话保存与 MCP 服务器注册（供 Claude Code/Codex 调用），并提供 pip 安装的客户端 SDK。桌面应用尚未发布，仅开放等候名单。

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

- 16 个按杀伤链阶段组织的专项 Agent，每个目标使用独立上下文窗口
- Kali 沙箱 + sandbox-net/decepticon-net 双网络隔离，LangGraph 经 Docker socket 驱动
- 基于凭据的分层 Provider 回退链，支持 eco/max/test 模型档位
- 可注册为 MCP 服务器供 Claude Code 与 Codex 使用，另提供 PyPI SDK

## 适用场景

- 在获得授权与 RoE 后让 Agent 自主执行红队演练攻击链
- 通过 pip SDK 在自研产品或研究编排器中复用其 Agent 工厂与工具
- 在 Claude Code/Codex 中以 MCP 方式调用渗透能力
- 用 XBOW 基准评测结果对比其他 AI 渗透 Agent

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L250: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L276: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5126 --> 25610
    line [6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560, 23903]
```

2026-11-27 6,833 → 2026-12-26 23,903（+17,070）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cecc4972197a` · [字段定义](../../DATASET.md)*
