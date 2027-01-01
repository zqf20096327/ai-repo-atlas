# VladoIvankovic/Codeep

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/VladoIvankovic/Codeep) · [官网](https://codeep.dev) · 个人维护

**终端里的自主编程 agent：读项目、跑命令、写代码并验证**

Codeep 是一个运行在终端（TUI）与 macOS 原生应用中的自主 AI 编程 agent，工作流为 Plan → Read → Edit → Verify → Summary。它自动检测项目类型、读取文件上下文、执行 shell 命令、生成并验证代码变更，另提供会话管理（自动保存、跨会话检索、checkpoint/rewind）、git 集成（diff/commit）与 @mentions 文件/目录/网页/git ref 注入。不带任何内置 provider 列表：用户自行在 providers.json 中配置任意 OpenAI/Anthropic 兼容 API 或本机 Ollama，密钥存于 OS keychain 并绑定到地址。4.0 为破坏性版本，移除了内置 slash 命令与 VS Code/Zed 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主 agent 模式：创建/编辑/删除文件、执行 shell 命令、分析代码库
- Bring your own provider：任意 OpenAI/Anthropic 兼容 API 及本机 Ollama，密钥存于 OS keychain 并按地址绑定
- 会话管理：自动保存、跨会话检索（/recall）、checkpoint 快照与 git 回滚
- @mentions 注入文件/目录/网页/git diff，带大小上限与缓存

## 适用场景

- 让 agent 自主定位并修复项目中的 bug 并跑测试验证
- 在终端中用本地 Ollama 模型做离线代码辅助
- 跨会话检索过往任务记录并恢复现场继续工作
- 用 AI 审阅未暂存改动并生成规范化 commit 信息

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Autonomous AI coding agent that reads your project, runs commands, and writes &amp; verifies code — deeper than aut
> L87: Codeep ships no list of providers: you bring your own. On the first start it
> L243: Codeep works as a **full AI coding agent** that autonomously:

## 星数曲线

```mermaid
xychart-beta
    title "VladoIvankovic/Codeep 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-30", "2027-01-01"]
    y-axis "stars" 19 --> 23
    line [22, 21, 20, 20]
```

2026-12-03 22 → 2027-01-01 20（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8b51b7ecd79d` · [字段定义](../../DATASET.md)*
