# memtomem/memtomem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/memtomem/memtomem) · [官网](https://memtomem.com/ltm/) · 组织维护 · 中文 README

**为 AI 编码 agent 提供本地 Markdown 长期记忆库与跨工具共享检索**

以 MCP 服务器与 `mm` CLI 形式运行的记忆层：将 agent 会话中完成的工作、决策与待办保存为本机 Markdown 文件，提供 BM25 关键词检索，启用嵌入后支持关键词+语义混合检索。通过插件或 MCP 注册接入 Claude Code、Codex CLI 等编码 agent，多工具共享同一本地存储；默认 hook-free，由用户或 agent 主动触发 save/brief/harvest 命令。提供 Web UI、浏览器演示与 Python SDK。当前状态为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- handoff save/brief/harvest 三个会话检查点命令，均需显式调用、不后台运行
- Markdown 文件本地存储，可直接读取、编辑与版本管理
- BM25 关键词检索默认无需 LLM；可选 ONNX 多语言嵌入做混合检索
- 一个存储跨 Claude Code、Codex CLI、OpenCode、Kimi Code、Antigravity 共享

## 适用场景

- 在一个编码 agent 结束会话后，切到另一个 agent 继续同一任务
- 把项目决策、bug 修复与偏好长期沉淀为本机可检索笔记
- 离线或隐私敏感环境下为 agent 提供不外发的记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > Stop in one coding agent and pick the work up in another. memtomem saves what was done, what was decided, and what

## 星数曲线

```mermaid
xychart-beta
    title "memtomem/memtomem 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-02 26 → 2027-01-01 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `970971d70e45` · [字段定义](../../DATASET.md)*
