# invertibleMatrix/filament

⭐ 55 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/invertibleMatrix/filament) · [官网](https://filamentdev.com) · 个人维护

**开发者的 agent 编排桌面应用：多模型多编码 agent 共享一份记忆**

开源的 agent harness，提供 Windows/macOS/Linux 桌面应用与 Linux 服务器形态。自带编码 agent 可接任意模型，Claude Code、Codex、Cursor 等 coding agent 也可在其内部以已有订阅运行；所有 agent 共享一份本地加密记忆，任务以 task graph 拆分并在各自 git worktree 并行执行。另提供本地 Anthropic/OpenAI 格式 API 端点（127.0.0.1:20300/20301），供其他工具接入已连接的全部模型。记忆引擎约 500 MB，首次启动离线自带安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带编码 agent 支持 task graph 拆分与多 agent 在独立 git worktree 并行
- 所有模型与 agent 共享一份本地加密记忆，可在界面中确认/修正/删除
- 本地 API 网关以 Anthropic/OpenAI 格式暴露所有已连接 provider 与 agent
- Agent loop 保持请求前缀逐字节一致以命中 provider prompt cache，Overview 页实时显示 cache 与上下文窗口

## 适用场景

- 把一个大任务拆给 Claude Code、Codex 等多个 agent 并行完成且互不冲突
- 让多个会话和模型之间延续项目上下文，不重复交代规则
- 给其他 SDK 工具一个统一本地端点访问全部已连接模型
- 导入既有 Claude Code/Codex/Cursor 聊天记录继续工作

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Filament is an open-source agent harness for developers: a desktop app for Windows, macOS and Linux, and a server f
> L31: 3. **A local API for your other tools**: one address on your computer for any Anthropic- or OpenAI-format client, w
> L102: - **One address for your other tools**: Claude Code, Codex or any SDK pointed at Filament reaches every model you 

## 星数曲线

```mermaid
xychart-beta
    title "invertibleMatrix/filament 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 14 --> 58
    line [17, 22, 30, 32, 34, 35, 45, 49, 53, 55]
```

2026-11-23 17 → 2026-12-09 55（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `632f1615775c` · [字段定义](../../DATASET.md)*
