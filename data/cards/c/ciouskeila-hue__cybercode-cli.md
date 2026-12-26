# ciouskeila-hue/cybercode-cli

⭐ 46 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ciouskeila-hue/cybercode-cli) · 个人维护 · 中文 README

**终端里的免费开源 AI 编码 agent（Claw Code 分发版）**

基于 Claw Code（Rust workspace，MIT）重命名的发行版：提供终端交互式 REPL 与一次性 prompt 模式，可读写文件、执行 shell 命令、搜索代码，并支持权限模式、会话恢复、JSON 自动化输出、插件/skills/MCP。默认接入 l0veyou 提供商（GitHub/linux.do OAuth 登录），亦支持 Anthropic API key、bearer token、代理及任意 OpenAI 兼容端点。需 Rust 工具链从源码构建；另有 Tauri 桌面 GUI 安装包。README 自述上游是实验性项目，可能有粗糙之处。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 终端 REPL 与一次性 prompt 模式，JSON 输出便于自动化
- 读写文件、运行 shell、搜索代码，附 read-only/workspace-write/danger-full-access 权限模式
- 支持 Anthropic API 与任意 OpenAI 兼容端点（Ollama/LM Studio/llama.cpp）
- Tauri v2 桌面 GUI，含 12 个内置 skills 一键安装

## 适用场景

- 在终端里让 AI agent 完成编码任务与代码库解释
- 对接本地 Ollama/llama.cpp 服务做离线编码辅助
- 通过 JSON 输出把 agent 嵌入自动化流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > CyberCode CLI is a rebranded distribution of the free, open-source
> L18: - Interactive terminal REPL for coding tasks, plus one-shot prompt mode
> L22: - Plugins, skills, and MCP support

## 星数曲线

```mermaid
xychart-beta
    title "ciouskeila-hue/cybercode-cli 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-27 45 → 2026-12-26 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7e79d92de239` · [字段定义](../../DATASET.md)*
