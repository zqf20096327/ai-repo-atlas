# spxrogers/agentsync

⭐ 43 · Go · MIT · 推送 2026-11-17 · [GitHub](https://github.com/spxrogers/agentsync) · [官网](https://agentsync.cc) · 个人维护

**统一同步多个 AI 编码代理的 MCP/记忆/技能配置**

Go 编写的 CLI 工具，用户在 ~/.agentsync/ 中以单一可提交源定义 MCP 服务器、记忆、技能与插件，经 agentsync apply 翻译投递到 32 个 AI 编码代理的原生配置（10 个深度适配器 + 22 个广度层）。支持双向同步与 drift 合并、age 加密的密钥引用、基于本地 git 历史的 apply 回滚，以及 CI 中以退出码检测配置漂移。当前为 beta（v0.1.0），部分投影为有损转换并在报告中说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次编辑投递到 32 个代理的原生配置格式，有损转换均在报告中呈现
- 双向同步：检测代理自身修改并提供采纳或覆盖的合并选项
- ${secret:…} 引用经 age 加密保险库解析，明文不写入可提交源
- apply 后保留本地-only git 检查点，agentsync revert 可回滚

## 适用场景

- 同时使用多个 AI 编码代理时避免重复维护各家的 MCP 与技能配置
- 在 CI 中检测配置漂移并在不同步时使构建失败
- 将含密钥引用的代理配置提交到 dotfiles 仓库
- apply 出错时回滚到之前的配置检查点

## 场景标签

 · 领域:开发工具/AI 编码代理配置管理

## 证据(README 行号)

> L5: Define your MCP servers, memory, skills, and marketplace plugins once in
> L6: `~/.agentsync/`. Run `agentsync apply`. They land — correctly translated — in
> L28: - **Bidirectional, chezmoi-style.** When an agent edits its own config, agentsync

## 星数曲线

```mermaid
xychart-beta
    title "spxrogers/agentsync 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-25", "2026-12-03"]
    y-axis "stars" 36 --> 44
    line [38, 39, 37, 40, 41, 42, 43, 43]
```

2026-10-31 38 → 2026-12-03 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `62936fff2c44` · [字段定义](../../DATASET.md)*
