# study8677/rename

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/study8677/rename) · [官网](https://github.com/study8677/rename) · 个人维护 · 中文 README

**自动改写 AI 编码会话标题并跨 8 工具搜索历史**

一个后台守护进程式 CLI：监控 Claude Code、Codex、Cursor、Antigravity、Continue、Zed、Windsurf、Aider 八种 AI 编码工具的本地会话存储，在会话空闲后用 LLM 或离线启发式重新生成标题，并写入各工具对应的存储格式。提供 `rename search` 跨工具按标题或正文检索历史会话，另带 macOS 原生菜单栏应用与 PySide6 图形界面（均为 CLI 的 viewer 层）。默认命名复用已登录的 claude/codex CLI，无需 API key；首次运行设基线时间戳，不触碰历史会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8 个 AI 编码工具的会话读取与标题写入（4 个稳定、4 个实验性）
- 默认 auto 命名后端复用已登录 claude/codex CLI，无需 API key，无 CLI 时退回离线启发式
- 跨工具搜索标题与消息正文，支持 --json 脚本集成
- 幂等设计：内容哈希判断、不覆盖人工标题、基线后才会改名

## 适用场景

- 找回被首条消息误导命名的 AI 编码历史会话
- 为多个 AI 编码工具建立统一的会话检索入口
- 长期后台运行自动维护会话标题且不影响旧记录

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L17: `rename` 在后台运行。会话一空闲下来,它就把标题改成这次工作真正变成的样子;
> L93: **标题是怎么来的。** 默认 rename 会调用你已经登录的 `claude`（或 `codex`）命令行
> L114: |工具|读取|写入|状态|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/rename 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-03 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3bb98fb38c4d` · [字段定义](../../DATASET.md)*
