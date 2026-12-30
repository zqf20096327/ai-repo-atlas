# indicozy/opencode-basalt

⭐ 3 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/indicozy/opencode-basalt) · [官网](https://opencode.ai) · 个人维护

**OpenCode 插件：自动发现本地 Basalt 服务器并注册其模型**

面向 OpenCode 用户的插件，定期探测本地运行的 Basalt LLM 服务器，将其配置中的模型自动填入 OpenCode 模型列表，并填入上下文限制、输出限制、图像输入、工具调用与 thinking 等级等设置。支持配置多个服务器（provider ID 以 basalt- 前缀），每 30 秒轮询一次，配置修改无需重启。限制：仅读取 Basalt，不启动服务器、不加载/卸载模型；需 OpenCode 2.2.6 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 Basalt 服务器并填充模型、上下文/输出限制、图像与工具调用设置
- 支持多服务器配置（basalt- 前缀 provider ID），每 30 秒轮询
- 支持在 OpenCode 中按 GPU 模式（split/peer/tensor）切换模型条目
- 支持 thinking 等级变体（none/low/high/max）

## 适用场景

- 在 OpenCode 中使用本地 Basalt 服务器模型而无需手动注册
- 管理多个本地 LLM 服务器并按 provider 分组模型
- 在多 GPU 环境下从 OpenCode 切换模型 GPU 模式

## 场景标签

 · 领域:LLM 基础设施/开发工具插件

## 证据(README 行号)

> L5: An OpenCode plugin for Basalt, the local LLM server. It finds your running Basalt server and adds its models to Open
> L90: - The plugin only reads from Basalt. It does not start the server, and it does not load or unload models itself.

## 星数曲线

```mermaid
xychart-beta
    title "indicozy/opencode-basalt 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `dd22e3a4f473` · [字段定义](../../DATASET.md)*
