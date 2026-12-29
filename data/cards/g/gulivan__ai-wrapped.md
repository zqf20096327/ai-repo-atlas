# gulivan/ai-wrapped

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/gulivan/ai-wrapped) · [官网](https://ai-wrapped.com) · 个人维护

**从编码 agent 本地日志生成年度使用统计故事的工具**

读取本机上 AI 编码 agent 写入磁盘的 JSONL/JSON 会话日志（22 种 agent），解析为统一的 token 数、工具调用与成本估算格式，聚合成日度统计并在本地 127.0.0.1 服务器上以故事式页面呈现：会话数、提示词数、agent 排名、花费图表、编码时段等。默认不联网上传，仅按 Share 时发布；较新的解析器只读取数字不读消息文本。通过 npx/bunx 运行，应用运行于 Bun。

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

- 支持读取 22 种编码 agent 的本地会话日志（Claude Code、Codex、Gemini CLI、Cursor 等）
- 本地运行：日志解析与页面服务均在 127.0.0.1，不主动上传数据
- 提供 agent 可调用的 stats/view/share 子命令与 SKILL.md 技能文件
- 支持 ChatGPT 等无终端助手通过 import 链接或离线 HTML bundle 生成

## 适用场景

- 统计我一年用各编码 agent 的 token 花费与使用时段
- 按模型和仓库拆解我的 AI 编码活动
- 生成可分享的年度报告链接或导出图片

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: No desktop app to install: `npx ai-wrapped@latest` reads the session logs on your machine, serves the stories from `
> L30: Built on top of agent-sessions session format discovery — reads JSONL/JSON session logs that AI coding agents write
> L64: - Total sessions, messages, tool calls, tokens, and estimated cost

## 星数曲线

```mermaid
xychart-beta
    title "gulivan/ai-wrapped 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-05 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `15e6adb89fc7` · [字段定义](../../DATASET.md)*
