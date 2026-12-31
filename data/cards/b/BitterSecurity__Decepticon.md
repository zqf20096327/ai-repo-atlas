# BitterSecurity/Decepticon

⭐ 31,912 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/BitterSecurity/Decepticon) · [官网](https://decepticon.red) · 组织维护

**面向红队的自主渗透测试 Agent，输出完整攻击链**

Decepticon 是一个终端 CLI 形式的自主红队 Agent：按杀链阶段组织 16 个专业 Agent（编排、侦察、利用、后渗透、漏洞研究等），读取 OPPLAN 并在操作员授权目标与 RoE 约束下执行攻击链。命令在 Kali Linux 沙箱（sandbox-net）持久 tmux 会话中运行，与 LiteLLM、PostgreSQL、LangGraph、Neo4j 构成的管理平面隔离，动态拉起 BloodHound CE、Sliver C2 等专用负载。README 标注 XBOW 基准 102/104 通过。桌面版未发布，仅提供 CLI 与 Docker Compose 栈，另可经 pip 安装客户端 SDK（需自行提供 LLM 代理与沙箱服务）。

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

- 16 个按杀链阶段组织的专业 Agent，每个目标独立上下文窗口
- 命令在 Kali 沙箱持久 tmux 会话中运行，支持交互式工具
- 双网络隔离设计（管理平面 decepticon-net / 沙箱平面 sandbox-net）
- 按层级配置的模型回退链，支持订阅 OAuth 接入

## 适用场景

- 在获书面授权的渗透测试中执行侦察、利用与横向移动
- 以攻击链方式验证防御体系而非扫描器式核查
- 通过 MCP 在 Claude Code / Codex 等编码代理中调用红队能力
- 作为 Python SDK 构建自定义编排器或研究集成

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L224: **Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, 
> L236: **Hardened sandbox isolation.** All commands run inside a Kali Linux sandbox on a dedicated operational network (`
> L250: 16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noi

## 星数曲线

```mermaid
xychart-beta
    title "BitterSecurity/Decepticon 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4520 --> 34402
    line [7010, 7036, 7135, 7184, 7474, 7737, 8635, 10119, 10767, 11107, 11327, 12260, 14622, 16745, 18968, 19859, 20449, 20968, 21807, 22548, 23109, 23560, 23903, 24298, 25796, 30125, 31912]
```

2026-12-02 7,010 → 2026-12-31 31,912（+24,902）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d33fbfc1d996` · [字段定义](../../DATASET.md)*
