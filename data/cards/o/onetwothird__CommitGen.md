# onetwothird/CommitGen

⭐ 11 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/onetwothird/CommitGen) · 个人维护

**开发者 CLI：从暂存 diff 生成 Conventional Commit 消息**

Go 编写的命令行工具，读取 git 暂存变更生成 Conventional Commit 消息，支持离线规则模式与多家免费/付费 AI 提供商及本地模型（Ollama、LM Studio、llama.cpp）。关键机制：提供商回退链（限流/坏 key/网络错误自动切换）、发送前掩码密钥等敏感信息、同一 diff 的消息缓存复用、git hook 与逐文件提交。还提供 PR 描述生成、release notes 生成和推送前消息改写，可在 GitHub Actions 中运行。单二进制无运行时依赖。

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

- 提供商回退链：限流/配额/坏 key 自动切换，末尾兜底离线模式
- 发送前掩码 API key/token/密码，检测到真实密钥时阻止自动提交
- 离线规则模式识别 15+ 种语言的类型/scope/breaking change
- 扩展功能：PR 描述、release notes、push 前消息改写

## 适用场景

- 让 AI 根据暂存代码变更起草规范的 commit 消息
- 公司私有代码用 Ollama 本地模型或离线模式生成消息
- 低配电脑/CI 环境下生成 commit 消息
- 推送前批量修正质量差的提交消息

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L29: - **Works for everyone.** No GPU, no API key and no internet? CommitGen still writes a Conventional Commit from you
> L94: |Provider|Cost|Speed|Runs on|Needs|Best for|
> L157: CommitGen [flags]              generate a message for the staged changes

## 星数曲线

```mermaid
xychart-beta
    title "onetwothird/CommitGen 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 12
    line [3, 4, 11, 11]
```

2026-12-09 3 → 2026-12-30 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `43dfa6959051` · [字段定义](../../DATASET.md)*
