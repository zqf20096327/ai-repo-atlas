# gulivan/ai-wrapped

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/gulivan/ai-wrapped) · [官网](https://ai-wrapped.com) · 个人维护

**读取本地编码 agent 日志，在浏览器生成年度用量故事**

一个 CLI 工具：扫描 Claude Code、Codex 等 20 余个 AI 编码 agent 写在磁盘上的 JSONL/JSON 会话日志，解析为统一的 token 数、工具调用与成本估算格式，在本地 127.0.0.1 启动 Bun 服务器，在浏览器中渲染 Spotify Wrapped 风格的故事页面。数据默认不上传，仅在用户按下 Share 时发布短链接；支持通过 SKILL.md 让 agent 生成带注释的 wrapped，并可用 --cloud 汇总 claude.ai/ChatGPT 等云端用量。 older sessions 可能已被 agent 清理，工具会标注受影响的日期范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 20 余个编码 agent 的本地会话日志（JSONL/JSON/SQLite）并做统一解析
- 本地 127.0.0.1 服务器渲染故事，数据默认不上传，分享时仓库可匿名化为代码
- 提供 SKILL.md，可让 Claude Code/Codex 等 agent 为每条故事添加注释并发布
- 较新的读取器（agy、DeepSeek、Grok、ZCode、Cursor）只取数值，不读消息文本

## 适用场景

- 统计一年来各编码 agent 的会话、token 与成本
- 查看自己写 prompt 的数量与高峰工作时段
- 生成可分享的年度编码用量故事卡片

## 场景标签

`LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: No desktop app to install: `npx ai-wrapped@latest` reads the session logs on your machine, serves the stories from `
> L30: Built on top of agent-sessions session format discovery — reads JSONL/JSON session logs that AI coding agents write
> L149: 1. On launch, the CLI scans known session directories for each agent

## 星数曲线

```mermaid
xychart-beta
    title "gulivan/ai-wrapped 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-05 14 → 2026-12-12 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d55802b5c16c` · [字段定义](../../DATASET.md)*
