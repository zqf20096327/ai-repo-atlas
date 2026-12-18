# BitterSecurity/Decepticon

⭐ 18,968 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**自主红队渗透测试 Agent，执行真实攻击链**

面向红队运营者的自主渗透测试 Agent：读取 OPPLAN 后按攻击链阶段编排 16 个专职 agent，执行侦察、利用、提权、横向移动与 C2；所有命令在隔离的 Kali 沙箱网络中以持久 tmux 会话运行，支持交互式攻击工具（msfconsole、sliver-client 等）。通过 Docker Compose 启动 LiteLLM、PostgreSQL、Neo4j、LangGraph 等本地服务，提供终端 CLI、MCP server、Python SDK 三种使用方式，按凭据声明构建多提供商回退链。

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

- 16 个按攻击链阶段组织的专职 agent，每个目标独立上下文窗口
- Kali 沙箱双网络隔离（management plane / sandbox-net），tmux 持久会话处理交互式工具
- 基于凭据的分级模型回退链（eco/max/test 三档 profile）
- 提供 CLI、MCP server（接入 Claude Code/Codex）与 pip SDK 三种接入方式

## 适用场景

- 在授权范围内让 agent 执行端到端红队攻击链
- 接入 Claude Code 或 Codex 作为编码 agent 的渗透工具
- 以 SDK 形式构建自定义编排器或安全研究集成

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L190: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L216: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5411 --> 20200
    line [6643, 6651, 6659, 6663, 6664, 6676, 6726, 6833, 6893, 6933, 6972, 7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968]
```

2026-11-19 6,643 → 2026-12-18 18,968（+12,325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2c7d6722b370` · [字段定义](../../DATASET.md)*
