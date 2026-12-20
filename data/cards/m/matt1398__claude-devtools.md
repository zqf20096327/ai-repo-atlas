# matt1398/claude-devtools

⭐ 4,089 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/matt1398/claude-devtools) · [官网](https://claude-dev.tools) · 个人维护

**给 Claude Code 用户的本地会话日志可视化调试工具**

读取本机 ~/.claude/ 目录中 Claude Code 已保存的会话日志与 transcript，在可视化界面中重建会话过程：工具调用的输入输出与 diff、扩展思考内容、子 agent 执行树（含 token、耗时、成本）、上下文窗口按 7 类的逐轮归因、压缩过程可视化、项目记忆 MEMORY.md 渲染，并支持 SSH 检查远程会话与本地会话归档。不包装或修改 Claude Code。提供 macOS/Linux/Windows 安装包、Homebrew、Docker 独立部署与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话日志重建工具调用、thinking 与子 agent 执行树
- 上下文窗口按 7 类逐轮 token 归因与压缩可视化
- 支持 Docker 部署、SSH 远程会话检查与本地会话归档
- 独立运行时零外呼网络请求，README 声明可 --network none 运行

## 适用场景

- 排查 Claude Code 会话中工具调用的具体输入输出
- 分析上下文窗口被什么占用、压缩时丢了什么
- 查看子 agent 的执行过程与 token/成本开销
- 在远程服务器上通过 SSH 检查会话日志

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7:  The debugging tool for Claude Code. Read session transcripts, inspect tool calls, track token usage — directly from
> L54: **claude-devtools is the debugging tool for Claude Code.** It reads the Claude Code logs and session transcripts al
> L149: claude-devtools does **not** wrap, modify, or interfere with Claude Code. It reads session logs that already exist

## 星数曲线

```mermaid
xychart-beta
    title "matt1398/claude-devtools 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4044 --> 4093
    line [4048, 4051, 4052, 4055, 4057, 4058, 4055, 4059, 4057, 4060, 4061, 4062, 4060, 4063, 4061, 4062, 4064, 4068, 4070, 4073, 4075, 4079, 4089, 4089]
```

2026-11-21 4,048 → 2026-12-20 4,089（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `be45d6ab06cd` · [字段定义](../../DATASET.md)*
