# xopcai/xopc

⭐ 46 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xopcai/xopc) · [官网](https://xopc.ai) · 组织维护 · 中文 README

**本地优先的个人 AI agent，统一管理工作记忆、任务与浏览器控制**

以本地 Gateway（~/.xopc/）为中心的个人 AI agent，桌面、移动、Web、浏览器扩展、终端 CLI/TUI 及 7 个消息渠道连接同一工作区。核心包括 Ada 个人 agent 的任务委托与验收检查、 governed 长期记忆（事实与推断分离、删除墓碑保护）、内置实时浏览器一键接管、外部编码 agent（Claude Code/Codex/Antigravity）接入与会话交接，以及双向 MCP。提供桌面安装包与终端脚本安装，支持接入自有 API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Governed 长期记忆：事实与推断分离、来源可溯、删除项墓碑保护
- 内置实时浏览器，移动端可查看 H.264 WebRTC 流并一键接管
- 一键接入 Claude Code/Codex/Antigravity 编码 agent，跨 agent 传递上下文
- 23+ 云端模型接入、OpenAI 兼容自定义端点及本地模型（Ollama/LM Studio/vLLM）

## 适用场景

- 在手机上继续电脑上的对话并审批 agent 的高影响操作
- 把多步骤工作委托给后台 agent，按验收标准审查真实产出文件
- 通过微信、飞书、Telegram 等聊天软件直接对话本地 agent 并审批工具调用
- 让 agent 操作网页流程，敏感步骤暂停等待人工确认

## 场景标签

`AI 助手` `Agent 记忆` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source, local-first personal AI agent for work and everyday life.
> L29: Most AI tools reset every time you open a new tab, leave your desk, or switch coding agents. **xopc** runs as a sin
> L119: - **Any model you choose:** 23+ built-in cloud providers (bring your own API keys or OAuth), custom OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "xopcai/xopc 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-28"]
    y-axis "stars" 40 --> 47
    line [41, 42, 43, 45, 46, 46]
```

2026-11-29 41 → 2026-12-28 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `00fd27aaf5c3` · [字段定义](../../DATASET.md)*
