# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 agent：一个 prompt 生成 SEO 就绪的网站与应用**

在终端运行的编码 agent：输入单个 prompt 后自动规划项目、选择脚手架、写文件、运行构建并自行修复错误，最后用内置的 Loophalt 安全扫描器扫描后才结束。支持传入 URL 预分析目标站点（技术栈、SEO 信号、sitemap）。零依赖，仅用 Python 3.10+ 标准库实现，模型 key 由用户自备；提供离线模式（--offline）强制只用本地模型并阻断网络出站。支持从 Claude Code、Codex、Cursor 等其他编码 agent 导入既有配置，带技能包、子 agent、插件 bundle 与分层项目记忆机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 prompt 完成规划→脚手架→构建→自修复→安全扫描的完整流程
- 零依赖：仅 Python 3.10+ 标准库，本地模型可无 key 运行
- --offline 离线模式阻断出站网络并拒绝托管 provider
- 从 Claude Code/Codex/Cursor/Copilot/Gemini CLI/Aider 导入配置

## 适用场景

- 从一句描述直接生成可上线的 SEO 就绪落地页或应用
- 在断网环境下用本地模型安全地进行代码生成与修复
- 把其他编码 agent 的配置、技能和命令迁移到本工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Hukix is a terminal coding agent (Claude Code-style) built around one
> L17: Zero dependencies. Python 3.10+ standard library only. Bring your own
> L50: export ANTHROPIC_API_KEY=...        # Anthropic (default model: claude-sonnet-4-5)

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2027-01-02"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2027-01-02 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0d48cc71a5df` · [字段定义](../../DATASET.md)*
