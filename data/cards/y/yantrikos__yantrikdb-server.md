# yantrikos/yantrikdb-server

⭐ 186 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/yantrikos/yantrikdb-server) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 提供带遗忘与矛盾检测的记忆数据库**

用 Rust 编写的认知记忆数据库，提供三种形态：嵌入库（Python/Rust）、MCP 服务器、HTTP 集群。核心机制包括时间衰减遗忘（可配置半衰期）、按请求触发的记忆合并去重、基于实体关系的矛盾检测，以及多信号召回评分（时间×重要性×相似度×图邻近）。通过 MCP 为 agent 提供 15 个记忆工具，支持 SQLite 本地存储或 openraft HA 集群、Prometheus 指标、静态加密。矛盾检测存在文档中声明的两条限制（按主语键控、系动词属性默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 时间衰减遗忘：记忆带半衰期，不查询则降低显现权重
- 主动式矛盾检测：基于可抽取的实体关系识别冲突记忆
- 15 个 MCP 工具接入 Claude Code/Cursor/Windsurf 等 MCP 客户端
- 支持 HTTP+二进制协议、openraft HA 集群与内置 /admin 管理控制台

## 适用场景

- 给 agent 配置跨会话持久记忆，自动召回决策与事实
- 合并同一主题的重复记忆片段以压缩存储
- 检测不同会话中写入的相互矛盾的事实
- 多机/多租户共享记忆的集群部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A memory database that forgets, consolidates, and detects contradictions.**
> L109: **The fastest adoption path.** One `pip install`, one config block, and your agent gets persistent memory that aut
> L146: ### The 15 MCP tools your agent gets

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-server 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 181 --> 187
    line [182, 183, 184, 186, 186]
```

2026-12-04 182 → 2027-01-02 186（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `76d381ee16a0` · [字段定义](../../DATASET.md)*
