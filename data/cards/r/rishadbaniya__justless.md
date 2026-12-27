# rishadbaniya/justless

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/rishadbaniya/justless) · 个人维护

**为编码 Agent 压缩命令输出与构建本地代码图的 Rust CLI**

单个本地 Rust 二进制，为编码 Agent 提供上下文层：压缩命令输出（cargo test 380 行压至 9 行）、26 语言代码图谱与文件大纲、精确回放归档原文（.justless/runs/）。通过 hooks、MCP 或 CLI 接入多个编码 Agent，含受影响测试选择、PR 影响面审查、密钥脱敏、API 代理与前缀漂移检测。构建需 Rust 1.91+ 与 C 编译器；100% 本地运行，无网络调用与遥测，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令输出压缩与自定义过滤器，每次截断可回链到归档精确行
- 26 语言代码图谱、离线交互式 HTML 图可视化与 AST 安全重构
- test --affected 覆盖 18 个测试运行器，可区分新增与既有失败
- 内置密钥脱敏，密钥进入模型上下文前完成掩码

## 适用场景

- 减少编码 Agent 读取工具输出的 token 消耗
- 离线浏览仓库代码图谱与依赖影响面
- 在长会话中保留可回放的精确命令输出归档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  One local Rust binary for your coding agent's entire context layer. Exact originals on demand.
> L28: Instead of gluing together separate shell wrappers, repo-map tools, AST servers, test selectors, proxies, and secre
> L38: |**Cache-safe API proxy & recall**|**Headroom**, **context-mode**|`wrap claude\|codex\|gemini`, `proxy --compact-li

## 星数曲线

```mermaid
xychart-beta
    title "rishadbaniya/justless 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-27"]
    y-axis "stars" 8 --> 18
    line [9, 10, 11, 12, 14, 15, 17, 16, 16]
```

2026-11-28 9 → 2026-12-27 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `73c4fec15785` · [字段定义](../../DATASET.md)*
