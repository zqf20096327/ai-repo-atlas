# aunysillyme/agent-personalizer

⭐ 23 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aunysillyme/agent-personalizer) · [官网](https://agent-personalizer.aunysillyme.dev) · 个人维护

**从单一来源为多款 AI 编码工具生成并同步个人自定义指令**

一个 CLI 工具，将用户的个人档案与规则源渲染为 Claude Code、Codex、Cursor、Gemini CLI、Hermes Agent 和 ChatGPT 各自读取的指令文件（CLAUDE.md、AGENTS.md、GEMINI.md、ChatGPT 粘贴文件），并提供漂移检查、会话摘要学习、安装/卸载与同步更新。分三级安装配置，本地运行、安装器不做网络调用，支持 CI 在 Linux/macOS/Windows 上验证。面向同时使用多款 AI 编码工具的个人用户，解决指令在各应用中分散漂移的问题。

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

- 单一档案与规则源渲染到每个 AI 各自的指令文件
- 漂移检查在生成副本偏离源时失败退出
- 经确认的会话条目写入 LEARNED.md 并分发到各目标文件
- 支持 --global 全局配置、--answers 无头安装与卸载清理

## 适用场景

- 在 Claude Code、Codex、Cursor、Gemini CLI 间保持个人偏好与规则一致
- 把经确认的纠错沉淀为跨工具共享的规则
- 为 ChatGPT 导出档案与回复指令粘贴文件
- 按 forbidden 列表在分享文件前拦截隐私字符串

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI custom instructions kept in sync across every AI you use:** Claude Code, Codex, Cursor, Gemini CLI, Gemini (via
> L9: **What you get:** One profile and one rule source, rendered into the exact file each AI reads, with a check that fai

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/agent-personalizer 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-28"]
    y-axis "stars" 18 --> 24
    line [19, 20, 21, 22, 23, 23]
```

2026-11-29 19 → 2026-12-28 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e0632ff21c5e` · [字段定义](../../DATASET.md)*
