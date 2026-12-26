# study8677/rename

⭐ 20 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/study8677/rename) · [官网](https://github.com/study8677/rename) · 个人维护 · 中文 README

**自动改写 AI 编程会话标题并跨 8 个工具搜索会话**

一个后台守护进程，监控 Claude Code、Codex、Cursor 等 8 个 AI 编码工具的本地会话存储，把停留在第一条消息的会话标题用 LLM 重新生成为最新内容摘要，并支持跨工具按标题或正文搜索历史会话。标题生成默认复用已登录的 claude/codex CLI，无需 API key，也可改为直连 Anthropic/OpenAI API 或离线启发式。带基线时间戳、内容哈希幂等判断、人工标题保护机制，附 macOS 原生菜单栏应用与 Python/PySide6 跨平台 GUI。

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

- 后台每 60s 扫描，只改空闲 ≥5 分钟且有新内容的会话，幂等无副作用
- 默认复用已登录 claude/codex CLI 生成标题，无需 API key；支持 anthropic/openai 直连与离线启发式
- 跨 8 个工具按标题或消息正文搜索会话
- macOS 原生菜单栏 app（SwiftUI）与 Windows/跨平台 GUI（PySide6），功能对等

## 适用场景

- 长期使用多个 AI 编码工具后，找回被第一条消息命名盖住的历史会话
- 批量重命名积压的旧 AI 对话记录
- 在菜单栏/仪表盘里统一查看多个工具的会话状态

## 场景标签

 · 领域:开发者工具/AI 编码会话管理

## 证据(README 行号)

> L7:  rename 把停在第一句话的 Claude Code / Codex / Cursor 会话标题改成最新内容
> L18: 然后用 `rename search` 跨工具找回任何历史会话。
> L113: |工具|读取|写入|状态|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/rename 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2b30f84fed5f` · [字段定义](../../DATASET.md)*
