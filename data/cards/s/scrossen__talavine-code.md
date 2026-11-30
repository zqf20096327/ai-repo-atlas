# scrossen/talavine-code

⭐ 3 · C# · MIT · 推送 2026-11-06 · [GitHub](https://github.com/scrossen/talavine-code) · [官网](https://talavine.com/talavine-code) · 个人维护

**带拒绝绕行与多模型比审的本地优先编码 Agent 桌面工具**

面向开发者的编码 harness：接入自有 API key（BYOK）或已安装的编码 CLI（BYOCLI，如 Claude Code），并可与本地 Ollama 模型混用。核心机制包括：模型拒绝时把剩余工作交接给另一配置模型（含本地 abliterated 模型回退）、自动模型选择与 /auto 重选、/compare 与 /review 多模型互评与 judge 裁决、个人/仓库记忆、浏览器与桌面控制、凭据保险库（DPAPI/Keychain 加密）、My apps 应用库用于构建并运行生成的应用。Windows 提供安装包（内含 .NET 运行时），macOS 14+ 需按步骤安装或从源码构建；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型拒绝交接机制，可回退到本地 abliterated/无审查模型
- /compare --judge 多模型同题对比、互评与裁决
- BYOK/BYOCLI：自有 API key 或 Claude Code/Codex 等 CLI 混用
- 个人与仓库记忆、凭据保险库、MCP 工具与 Chrome/桌面控制

## 适用场景

- 在模型拒绝任务时自动换模型完成剩余编码工作
- 同一提示发给多个模型对比方案后再决定实现路线
- 从 UI 创建应用、在聊天中迭代构建并本地运行预览
- 混合使用云端 API 与本地 Ollama 模型管理编码任务

## 场景标签

`编码 Agent` `代码审查` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: You're a responsible adult. You decide what to build. Talavine Code lets you
> L52: - **Put your own hardware to work.** Connect Ollama and select installed, tool-capable local models
> L63: - **You asked it to work. Let it work.** In the default `auto` mode, a user-requested

## 星数曲线

```mermaid
xychart-beta
    title "scrossen/talavine-code 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `19d987488795` · [字段定义](../../DATASET.md)*
