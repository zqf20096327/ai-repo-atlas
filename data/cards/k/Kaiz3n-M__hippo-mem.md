# Kaiz3n-M/hippo-mem

⭐ 3 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Kaiz3n-M/hippo-mem) · 个人维护

**为 AI 编码代理提供跨会话本地长期记忆的 MCP 服务**

单个 Rust 二进制，通过 MCP 协议为 Claude Code、Codex CLI、Gemini CLI 等编码代理提供跨会话记忆：记忆存为本机 SQLite 文件，检索与排序用本地小模型在 CPU 上完成，默认不调用 LLM。提供记忆查看编辑界面、隐私标记、过时提示、git 团队共享、历史会话转录搜索，setup 命令自动配置各代理的 hooks 或工具接入。默认不联网，模型下载约 290 MB；可选 capture 功能调用 Claude 计划上的 Haiku 读取会话并提取事实。英文效果最佳，记忆文件不加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制、本地 SQLite 存储、默认无 LLM 调用与无遥测
- 支持 18 种编码代理的 setup 自动配置（hooks 或 MCP 工具）
- git 团队共享记忆（.hippo/memes.jsonl），无需服务器
- 附带评测数据与已知局限说明（含失分案例）

## 适用场景

- 让编码代理记住偏好、部署方式与设计决策，跨会话复用
- 团队通过 git 共享项目约定而无中心服务器
- 在本地检索历史编码会话的逐字记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  hippo-mem gives your AI coding agent a memory that lasts between sessions, stored on your own machine.
> L95: - **Local.** Memories are one SQLite file on your machine. No account, no API
> L145: "Via tools" means the agent calls `recall` itself. Any other MCP client works

## 星数曲线

```mermaid
xychart-beta
    title "Kaiz3n-M/hippo-mem 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `08d77b7e2949` · [字段定义](../../DATASET.md)*
