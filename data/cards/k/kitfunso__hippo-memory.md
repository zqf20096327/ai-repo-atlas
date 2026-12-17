# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给多编码 Agent 共享本地记忆库，避免换工具重头教**

Hippo 以 npm 包形式为编码 Agent 提供共享记忆层：session 结束的 hook 捕获用户以 always/never/must 表述的规则与错误，写入项目内 `.hippo/` SQLite 存储，并生成可提交、可 grep 的 markdown 镜像；检索默认走关键词匹配，零模型调用、零运行时依赖，可选本地 Transformers.js 嵌入器（约 480 MB）做语义召回。配套 daily 定时学习 git 提交、dashboard 面板、MCP server（13 个工具）及对 Claude Code/Codex/Cursor 等多 agent 的 hook/插件接入。预注册基准显示重复错误率下降；商业版（SSO/托管）处于规划阶段。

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

- 默认路径零 LLM 调用存取记忆，SQLite + markdown 镜像可 git 提交与 PR 评审
- 单一存储被所有 agent 读取：支持 Claude Code、Codex、Cursor、Gemini CLI、任意 MCP 客户端等
- 记忆衰减机制：错误标记削弱、supersede 替换、未用记忆随时间淡化
- hippo sleep 可选外发 LLM，支持 HIPPO_LLM_BASE_URL 指向 OpenAI 兼容自托管端点

## 适用场景

- 同时使用多个编码 agent 时让修正一次的规则在所有会话生效
- 把团队 agent 规则作为 markdown 提交进仓库做代码评审
- 在内网自托管模型端点上做 agent 记忆抽取，数据不出机器

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L152: |Any MCP client|`hippo mcp`, 13 tools|
> L23: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17"]
    y-axis "stars" 792 --> 810
    line [794, 795, 794, 793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809]
```

2026-11-18 794 → 2026-12-17 809（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d156221cb29e` · [字段定义](../../DATASET.md)*
