# esengine/kite-ide

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/esengine/kite-ide) · [官网](https://esengine.github.io/kite-ide/) · 个人维护 · 中文 README

**本地运行的桌面 AI agent 工作区：编码与日常任务**

基于 Tauri 2 与 Rust 核心的桌面应用，提供两种工作方式：Code 模式将编辑器、终端与 agent 并列，支持逐项审查变更与回滚到检查点；Simple 模式面向不读代码的用户，通过实时预览观察 agent 修改结果。同一 agent 核心另有终端版，可在服务器、SSH 会话与 CI 脚本中运行，支持子任务拆分与花费上限。无账号、不经过厂商服务器，模型密钥保存在系统钥匙串。Windows 未代码签名，Linux 桌面版需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- BYOK 接入 Anthropic、OpenAI、Gemini、DeepSeek、Kimi、Ollama 或兼容中转
- 变更审查与任意检查点回滚机制
- 终端版支持 CI 脚本调用（--json、退出状态 3 表示需人工介入）
- 子任务机制：每个子任务可配独立模型与花费上限

## 适用场景

- 在本地环境用自有 API key 进行 agent 辅助编码
- 在服务器或 SSH 会话中用终端 agent 修复失败的测试
- 让不读代码的成员通过预览界面描述需求并查看结果

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop AI agent workspace for code and everyday work.
> L28: An editor, terminal and agent side by side. Review every change and roll back to any checkpoint.
> L39: The same agent runs in a terminal, for servers, SSH sessions and scripts. It is the same Rust core as the desktop a

## 星数曲线

```mermaid
xychart-beta
    title "esengine/kite-ide 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 3 --> 7
    line [4, 6]
```

2026-12-02 4 → 2026-12-03 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `f4bc3ea112d4` · [字段定义](../../DATASET.md)*
