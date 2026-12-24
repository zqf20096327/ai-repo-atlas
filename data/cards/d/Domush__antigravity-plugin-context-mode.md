# Domush/antigravity-plugin-context-mode

⭐ 241 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Domush/antigravity-plugin-context-mode) · [官网](https://domush.github.io/antigravity-plugin-context-mode/) · 个人维护

**为 Google Antigravity 削减 90%+ 上下文占用的本地插件**

专为 Google Antigravity App 构建的本地优先插件：拦截终端命令输出、构建日志与大文件读取，避免其涌入对话历史；提供 7 个 MCP 工具（ctx_execute/ctx_search/ctx_batch 等），基于本地 SQLite FTS5 BM25+Trigram 检索已索引的工作区内容，v2.0 支持 15+ 语言的语法感知分块。数据全部留在本地，零网络调用，运行时零依赖（纯原生 Node.js）。通过 npx 安装到全局或单工作区。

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

- 拦截大文件读取与命令输出，官方实测节省 90%–99% token
- 7 个 MCP 工具：沙箱脚本执行、FTS5 检索、批量命令、统计报告等
- 15+ 语言 AST/语法感知分块，保持方法与标题完整
- 100% 本地：SQLite 存储 + 零网络调用 + 零运行时依赖

## 适用场景

- AI 编码代理读取大型构建日志时避免上下文膨胀
- 在 Antigravity 中搜索项目源码而不整文件倾倒进对话
- 减少模型配额消耗与触发上下文上限的频率

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Antigravity Context Mode** is a free, local-first plugin built specifically for the **Google Antigravity App**. I
> L95: Once installed, Context Mode provides 7 specialized tools under `context-mode_ctx` that return clean, readable Mark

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ae631fb1b6f1` · [字段定义](../../DATASET.md)*
