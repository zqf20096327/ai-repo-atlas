# Domush/antigravity-plugin-context-mode

⭐ 241 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Domush/antigravity-plugin-context-mode) · [官网](https://domush.github.io/antigravity-plugin-context-mode/) · 个人维护

**Google Antigravity 插件：拦截工具输出以削减上下文 token**

面向 Google Antigravity App 的本地插件，通过拦截工具调用结果（终端命令输出、构建日志、大文件读取）防止对话上下文膨胀，宣称节省 90% 以上 prompt token。机制包括语言感知的 AST 分块（支持 15+ 语言）、SQLite FTS5 BM25 + Trigram 检索（ctx_search）、沙盒脚本执行（ctx_execute）、分层 JSON 配置与保留策略，7 个 MCP 工具，数据全部存于本地 SQLite，零运行时依赖，通过 npx 安装，仅支持 Antigravity App。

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

- 自动拦截无界文件转储与命令输出，防止上下文膨胀
- AST/语法感知分块引擎，保持方法与标题完整
- 本地 SQLite FTS5 BM25 + Trigram RRF 检索，按工作区隔离并遵守 .gitignore
- 7 个 MCP 工具及内置实时统计仪表盘

## 适用场景

- AI 编码代理执行长构建日志或测试输出时避免上下文爆满
- 减少每轮对话 token 消耗以延长代理可工作轮数
- 在本地索引工作区文件并按需检索代码片段

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: **Antigravity Context Mode** is a free, local-first plugin built specifically for the **Google Antigravity App**. I
> L95: Once installed, Context Mode provides 7 specialized tools under `context-mode_ctx` that return clean, readable Mark
> L67: * 🛡️ **Automated Interception**: Blocks unbounded file dumps and commands before they bloat your context window.

## 星数曲线

```mermaid
xychart-beta
    title "Domush/antigravity-plugin-context-mode 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 119 --> 252
    line [130, 143, 149, 151, 153, 156, 158, 165, 169, 173, 175, 179, 187, 191, 199, 209, 212, 220, 228, 230, 233, 234, 236, 238, 240, 241]
```

2026-11-25 130 → 2026-12-24 241（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e0e29447c862` · [字段定义](../../DATASET.md)*
