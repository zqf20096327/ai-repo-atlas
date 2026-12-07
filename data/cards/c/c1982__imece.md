# c1982/imece

⭐ 37 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/c1982/imece) · 个人维护

**在多台机器间分派任务的 P2P 编码代理协作网络**

用 Go 编写的 CLI 工具，通过 MCP 把用户已有的编码代理（Claude Code、Cursor、Codex 或任意 MCP 客户端）连接成跨机器的任务网络：一个代理拆分任务为卡片并发布，其他机器上的代理领取、执行并回传签名结果，发布方验收或拒收。节点经 IPFS 公共网络发现彼此并直连，无服务器、无账号，凭一个共享密钥加入网络。任务卡用 ASD-STE100 简化英语编写，项目级任务按波次拆卡并在集成分支合并。安装脚本将其作为后台服务运行并提供本地仪表盘。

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

- 无服务器 P2P 网络：经 IPFS 发现节点、NAT 穿透后直连，任务数据不经中继
- 每个结果带签名，由发布方代理验收或拒收
- 任务卡以 ASD-STE100 简化英语编写，任何模型的 worker 读取一致
- 等待任务的 worker 运行 imece wait，无模型在环，空闲无消耗

## 适用场景

- 把一个大任务拆成卡片分给多台机器上的编码代理并行完成
- 跨设备协调 Claude Code / Cursor / Codex 代理团队
- 私有网络内多个代理协作并互检结果

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: imece turns the agents you already use (Claude Code, Cursor, Codex, or any MCP client) into a small team.
> L26: - **Use the agents you have.** imece does not run a model. It gives your agent a set of MCP tools and commands.

## 星数曲线

```mermaid
xychart-beta
    title "c1982/imece 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3 --> 40
    line [6, 16, 27, 29, 36, 37, 37]
```

2026-11-30 6 → 2026-12-07 37（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d29efb75c6e5` · [字段定义](../../DATASET.md)*
