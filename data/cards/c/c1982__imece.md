# c1982/imece

⭐ 39 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/c1982/imece) · 个人维护

**让多台机器上的编码 Agent 通过 P2P 网络分工协作**

基于 MCP 的私有 P2P 任务网络：一台机器上的 Agent 把工作拆成任务卡发布，其他机器上的 imece 应用逐卡运行本地编码 Agent（Claude Code、Cursor 或 Codex）并回传结果，发布方核验接受或拒绝。节点经公共 IPFS 网络发现并穿透 NAT 直连，无中央服务器与账号，凭一个 secret 加入网络。结果带签名，代码以分支上的 commits 形式返回；任务卡用 ASD-STE100 简化英语书写。macOS/Linux/Windows 提供安装脚本与 Homebrew，另可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 工具与命令把现有编码 Agent 组成多机协作网络
- 无服务器架构：经 IPFS 发现节点、NAT 穿透后直连，任务数据不经中继
- 结果签名核验机制，代码以分支 commits 回传
- 本地 dashboard 管理节点、任务、成员与实时 Agent 日志

## 适用场景

- 把一个大型编码任务拆成卡片分给多台机器并行完成
- 团队内私有网络共享空闲机器上的编码 Agent 算力
- 非开发者（设计、产品、QA）通过 /imece-report 提交任务并查看证据

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: imece turns the agents you already use (Claude Code, Cursor, Codex, or any MCP client) into a small team.
> L27: - **Use the agents you have.** imece has no model of its own. It gives your agent MCP tools and commands to give

## 星数曲线

```mermaid
xychart-beta
    title "c1982/imece 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 3 --> 42
    line [6, 16, 27, 29, 36, 37, 38, 39, 39]
```

2026-11-30 6 → 2026-12-20 39（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9ae84523f1bd` · [字段定义](../../DATASET.md)*
