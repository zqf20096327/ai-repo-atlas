# rohitg00/agentmemory

⭐ 30,992 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护

**为 AI 编码 agent 提供本地持久记忆的服务与 MCP 工具集**

AgentMemory 在本地运行一个记忆服务器，通过 hooks、MCP 和 REST 捕获编码 agent 的会话事件，使决策与修复记录可被检索；数据默认留在本机，支持 Claude Code、Codex CLI 等约 30 个 agent 宿主的连接配置。关键词检索无需 API key（BM25），可选本地或远程嵌入实现语义搜索，观察压缩为可选功能。自带实时查看器可浏览、编辑、导出与删除记忆，另提供 HotpotQA/LoCoMo 检索基准对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具、12 个自动捕获 hooks，跨 agent 共享同一记忆库
- keyless 模式下 BM25 关键词检索，本地嵌入（all-MiniLM-L6-v2）实现设备端语义召回
- 记忆数据默认存于本机平台目录，支持 --data-dir 与多实例隔离
- 提供 Docker Sandboxes kit 与自托管镜像两种容器化形态

## 适用场景

- 让 Claude Code 中保存的决策在 Codex 中被召回
- 多个编码 agent 连接同一守护进程共享项目历史
- 在无 API key 的离线环境下进行关键词记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 30400 --> 31026
    line [30452, 30469, 30499, 30519, 30535, 30550, 30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974]
```

2026-11-19 30,452 → 2026-12-18 30,974（+522）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `279b42bda7d1` · [字段定义](../../DATASET.md)*
