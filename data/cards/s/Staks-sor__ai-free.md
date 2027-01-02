# Staks-sor/ai-free

⭐ 235 · JavaScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Staks-sor/ai-free) · [官网](https://stas-sor.ru/) · 个人维护 · 中文 README

**给开发者的本地 AI 客户端：把网页版聊天接入项目/API/CLI/IDE**

本地运行的 Node.js 应用，通过浏览器会话登录将 DeepSeek、Qwen、ChatGPT、Google AI Mode、GLM 五个网页聊天统一到聊天窗口（localhost:4317）、终端 REPL 与 OpenAI/Anthropic 兼容 API（localhost:4318），供 VS Code、PyCharm 等工具接入。内置 /code 开发代理（可读写文件、运行允许的命令）、SQLite FTS5 + Markdown 的长期记忆与记忆图谱、skills 自动匹配机制、语音输入（Parakeet V3 按需下载）。需 Node.js ≥22、网络连接；Qwen/DeepSeek 登录还需 Python 3.10+。个人使用免费，模型使用受各服务商规则与限额约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四/五家网页聊天统一到一个窗口，浏览器登录一次后本地保持会话
- OpenAI 与 Anthropic 兼容 API（localhost:4318）供 IDE 插件接入
- /code 代理：workspace 文件读写、允许的命令执行、AGENTS.md 项目规则注入
- 长期记忆（SQLite FTS5 + Markdown vault）与 task↔file↔bug↔fix 记忆图谱

## 适用场景

- 把网页版 AI 聊天当作项目内的编码代理使用
- 用兼容 API 让 Continue、Kilo Code 等 IDE 工具接入这些模型
- 在终端 REPL 里对项目提脚本化问题
- 跨会话积累项目记忆与技能，处理重复性开发任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L53: > Локальный AI-клиент, который превращает веб-чаты DeepSeek, Qwen, ChatGPT и Google AI Mode в инструмент для разраб
> L76: - 🔌 **Совместимые API** (`localhost:4318`): OpenAI и Anthropic для Kilo Code, Continue и других IDE.
> L22: Для разработчиков, которые используют веб-чаты AI и хотят работать с ними в проекте, через API, CLI или IDE. Возмож

## 星数曲线

```mermaid
xychart-beta
    title "Staks-sor/ai-free 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 230 --> 236
    line [231, 232, 231, 232, 233, 234, 233, 234, 235, 235]
```

2026-12-04 231 → 2027-01-02 235（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `324b02333642` · [字段定义](../../DATASET.md)*
