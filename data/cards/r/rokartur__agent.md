# rokartur/agent

⭐ 26 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/rokartur/agent) · [官网](https://agent.rokartur.com) · 个人维护

**单二进制 Rust 编码 agent CLI：多账号轮换、可回滚改动**

一个以 Rust 单二进制发行的终端编码 agent。通过订阅账号登录（Claude、ChatGPT、GitHub Copilot、Grok），账号达到限额时自动切换到下一个；也支持粘贴 Anthropic 或 OpenRouter API key 走按量付费。提供终端 UI、一次性问答（stdout 输出）与 headless JSONL 事件三种运行方式。改动可回退（含文件本身）；按行锚点的编辑在文件已变化时会被拒绝；每次编辑后由语言服务器与 edit-hooks 报告错误供其修复。支持子代理、git worktree 会话、远程会话接续、MCP 服务器与插件扩展。以 GPL-3.0-or-later 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多订阅账号与 API key 混用，限额自动切换（支持 usagefleet 账号池）
- Esc 两次回退到更早 prompt 且文件状态一并回退
- headless JSONL 事件输出，用于脚本与 CI
- 插件、MCP 服务器、技能与保存的工作流，均在 ~/.agents 目录

## 适用场景

- 在终端里让 agent 修复 lint、排查测试不稳定问题
- 在 CI 中以 headless 模式运行编码任务
- 多个 Claude/ChatGPT 订阅账号的额度池化管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: agent                              # terminal UI; /login to pick Claude, ChatGPT, GitHub Copilot or Grok
> L40: - **Any model.** Any OpenAI- or Anthropic-compatible server, Ollama and LM Studio included.

## 星数曲线

```mermaid
xychart-beta
    title "rokartur/agent 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 27
    line [11, 18, 20, 23, 26]
```

2026-12-14 11 → 2026-12-19 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `32774071e5c8` · [字段定义](../../DATASET.md)*
