# Domush/antigravity-plugin-context-mode

⭐ 254 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Domush/antigravity-plugin-context-mode) · [官网](https://domush.github.io/antigravity-plugin-context-mode/) · 个人维护

**Google Antigravity 插件：拦截工具输出，削减上下文 token 占用**

面向 Google Antigravity App 的本地优先插件，通过拦截终端命令、构建日志与大文件读取，阻止大段文本涌入对话历史。提供 7 个 MCP 工具（ctx_execute/ctx_search/ctx_batch 等），基于本地 SQLite FTS5 索引与 BM25+Trigram 检索，支持 15+ 编程语言的语法感知分块，保留完整方法与标题层级。数据全部存于本机 `~/.context-mode/context.db`，无网络调用。零运行时依赖，需 Node.js 原生 `node:sqlite`，Windows/macOS/Linux 可用。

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

- 自动拦截大文件读取与命令输出，分页返回摘要
- ctx_search 提供本地 SQLite FTS5 BM25+Trigram 检索，返回完整方法与行号范围
- 15+ 语言的 AST 语法感知分块，不切断方法/标题/堆栈
- 100% 本地索引与零网络调用，侧车面板实时统计节省 token

## 适用场景

- 在 Antigravity 中跑测试套件或读取构建日志时避免上下文膨胀
- 按项目工作区索引和搜索代码库而不用整文件塞进对话
- 多轮 agent 会话中防止早期指令被淹没

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Antigravity Context Mode** is a free, local-first plugin built specifically for the **Google Antigravity App**. I
> L95: Once installed, Context Mode provides 7 specialized tools under `context-mode_ctx` that return clean, readable Mark
> L74: * 🔒 **100% Local & Private**: All indexed data stays on your machine in `~/.context-mode/context.db`. Zero network 

## 星数曲线

```mermaid
xychart-beta
    title "Domush/antigravity-plugin-context-mode 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 157 --> 262
    line [165, 169, 173, 175, 179, 187, 191, 199, 209, 212, 220, 228, 230, 233, 234, 236, 238, 240, 241, 240, 243, 244, 245, 250, 253, 254]
```

2026-12-03 165 → 2027-01-01 254（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `49cef186b13a` · [字段定义](../../DATASET.md)*
