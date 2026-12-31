# NoobBandi/Prism

⭐ 4 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/NoobBandi/Prism) · 个人维护 · 中文 README

**桌面 AI 编程 agent：Rust 引擎+Tauri 2，接入自选模型读写运行代码**

Prism 是一个桌面 agentic 开发环境（ADE），以 Rust agent 引擎嵌入 Tauri 2 应用。它读取、编辑项目文件并运行命令，变更前需用户批准；通过 API key、ChatGPT 计划登录或自托管服务器（Ollama/LM Studio）接入任意 OpenAI 兼容端点，密钥存于系统 keyring。功能覆盖三级审批与沙箱、diff 工作台、多 AI 群组协作、MCP 服务器与子代理、SSH 远程主机操作、图像视频生成库，界面支持英语与繁体中文。主要在 macOS 上开发测试，Windows/Linux 构建测试较少（预览阶段）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自选模型：云预设、局域网自托管服务器或 ChatGPT 计划登录，API key 存于系统 keyring
- 三级审批、工作区沙箱与每次变更前的可回滚检查点
- 多 AI 群组：lead 与成员 @ 响应、任务交接、长期待命指令与消费限额
- MCP 服务器、Skills 与自定义子代理，格式与 Codex/Claude 相同

## 适用场景

- 让 agent 定位并修复代码 bug，审批变更后自动运行测试
- 在群组中让多个 AI 分工协作完成任务
- 通过 SSH 让 agent 操作自己的远程服务器
- 用自托管模型在本地离线环境运行编程代理

## 场景标签

`编码 Agent` `多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Prism is a desktop agentic development environment (ADE): a Rust agent engine in a Tauri 2 app.**
> L14: Prism reads, edits and runs commands in your project folder, and asks before it changes anything. Bring your own mo

## 星数曲线

```mermaid
xychart-beta
    title "NoobBandi/Prism 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f9fdda554e0e` · [字段定义](../../DATASET.md)*
