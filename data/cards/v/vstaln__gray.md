# vstaln/gray

⭐ 32 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vstaln/gray) · [官网](https://gray.alignment.id) · 组织维护

**终端 AI 编码 agent：单 Rust 二进制，可换任意模型**

以单个静态 Rust 二进制发布的终端编码 agent（MIT 许可）。核心 harness 保持精简：默认一行系统提示、仅一个 bash 工具，通过插件扩展 Desktop、Recall、Subagents、Voice 等能力，支持 skills、plugins、cron、可恢复的 JSONL 会话与自动压缩上下文窗口。模型侧使用用户自己的 API key，可接入 Claude、OpenAI 兼容端点或经 Ollama 使用本地模型。提供 Linux/macOS/Windows 安装脚本与三平台桌面应用；README 说明其以用户权限直接运行模型生成的 shell 命令、无内置沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态 Rust 二进制，默认仅一个 bash 工具以降低提示与缓存开销
- 插件以本地二进制形式运行，非将大量 MCP 模式塞入每次请求
- 可恢复 JSONL 会话与自压缩上下文窗口
- /models 命令切换 provider 与模型，含 Ollama 本地模型

## 适用场景

- 在终端里让 agent 完成编码任务并延续之前的会话
- 用自有 API key 接入 Claude、OpenRouter 或本地模型做开发
- 通过 cron 与插件实现定时任务、记忆等常驻能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A terminal coding agent. One Rust binary, your choice of model.
> L40: In Gray, type `/models` to pick a provider and model. Use Claude, an OpenAI-compatible endpoint, or a local model t

## 星数曲线

```mermaid
xychart-beta
    title "vstaln/gray 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 32, 32]
```

2026-12-04 28 → 2027-01-02 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `846cbc236945` · [字段定义](../../DATASET.md)*
