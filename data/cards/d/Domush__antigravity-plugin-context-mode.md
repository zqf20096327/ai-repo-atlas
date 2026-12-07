# Domush/antigravity-plugin-context-mode

⭐ 179 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Domush/antigravity-plugin-context-mode) · [官网](https://domush.github.io/antigravity-plugin-context-mode/) · 个人维护

**为 Google Antigravity 减少上下文占用、防上下文膨胀的本地插件**

专为 Google Antigravity App 构建的本地优先插件，通过拦截大文件读取与终端命令输出、按语言感知分块和本地 SQLite FTS5 索引，将日志/源码压缩为摘要与分页片段，降低每轮 token 消耗。安装后提供 7 个 MCP 工具（执行、搜索、批量命令、统计、状态恢复、健康检查、清理），带侧边仪表盘与可调读取阈值。零运行时依赖，仅依赖 Node.js 原生 sqlite，数据全部留在本地。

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

- 自动拦截无上限的文件转储与命令输出，防止上下文膨胀
- 支持 15+ 编程语言的语法感知分块，保持方法/标题完整
- 本地 SQLite FTS5 索引与 BM25+Trigram 搜索，零网络调用
- 提供 7 个 MCP 工具与实时 token 节省仪表盘

## 适用场景

- AI 编码 agent 频繁读取大日志导致上下文溢出时压缩 token 占用
- 在 Antigravity 中执行测试套件/编译输出后仅检索关键片段
- 需要本地私有索引、不上传数据的环境

## 场景标签

 · 领域:开发者工具/AI 编码插件

## 证据(README 行号)

> L11: **Antigravity Context Mode** is a free, local-first plugin built specifically for the **Google Antigravity App**. I
> L94: Once installed, Context Mode provides 7 specialized tools under `context-mode_ctx` that return clean, readable Mark

## 星数曲线

```mermaid
xychart-beta
    title "Domush/antigravity-plugin-context-mode 星数(近 19 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 39 --> 191
    line [51, 58, 67, 85, 99, 107, 123, 130, 143, 149, 151, 153, 156, 158, 165, 169, 173, 175, 179]
```

2026-11-16 51 → 2026-12-07 179（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `479b53220fa4` · [字段定义](../../DATASET.md)*
