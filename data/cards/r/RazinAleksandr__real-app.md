# RazinAleksandr/real-app

⭐ 44 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/RazinAleksandr/real-app) · [官网](https://real-agents.dev/) · 个人维护

**多编码 Agent 会话管理应用：一张 Map 看清谁在工作**

面向同时运行多个编码 Agent 会话的桌面/移动应用：把 Claude Code、Codex、Qwen Code 等会话集中到一个窗口，用 Map 显示各会话状态（工作中/待回复/空闲），Spaces 按项目隔离账号与工作目录，AJournal 记录可被 Agent 读取的项目笔记，Proactive 层在获得用户确认后提示被搁置的工作。手机端通过端到端加密中继访问同一会话。支持 brew/dmg/exe 安装，也可在 Linux 服务器上自托管。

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

- Map 视图按 Space/项目/会话三级展示各 Agent 工作状态
- 会话保持原生形态，终端与 VS Code 可同时打开同一 Claude Code 会话
- Spaces 支持每个空间独立账号，兼容 Anthropic 兼容 API 接入其他提供商
- 手机端经端到端加密中继访问，中继只见密文

## 适用场景

- 同时管理多个编码 Agent 会话，一眼看清哪些在等回复
- 在手机上回答 Agent 提出的问题
- 按客户或项目隔离不同的 Claude/Codex 账号
- 用语音记录想法并拆分为项目笔记供 Agent 使用

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L5: **Real** is a free, open-source app for Mac and Windows, for people who run many coding-agent sessions at once:
> L35: You need at least one agent installed: Claude Code,
> L104: Real is a Node server (four dependencies, no framework), a React UI and a Swift shell. CONTRIBUTING.md

## 星数曲线

```mermaid
xychart-beta
    title "RazinAleksandr/real-app 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 48
    line [3, 5, 6, 12, 15, 19, 21, 22, 31, 40, 42, 43, 44, 44]
```

2026-12-09 3 → 2026-12-27 44（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6d9e94b16f8` · [字段定义](../../DATASET.md)*
