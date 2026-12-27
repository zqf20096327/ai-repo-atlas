# apoapostolov/hermes-agent-awesome-plugins

⭐ 73 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/apoapostolov/hermes-agent-awesome-plugins) · 个人维护

**为 Hermes Agent 桌面与 CLI 用户提供 28 个插件的插件包**

面向 Hermes Desktop/CLI 的可安装插件集：覆盖 provider 配额查看与密钥轮换、卡死工具中断、推理与迭代预算、会话外观/置顶/滚动、内存写入审批、RSS 阅读器、无线电播放等。分 personal/（深度依赖桌面内部接口，桌面更新可能失效）与 public/（遵守插件 SDK 契约）两棵树，21 个插件由 hermes-pack.yaml 以 SHA 钉住，可按 URL 单独安装。MIT 许可，Python 与 JavaScript 编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个插件、26 个有 public 版，21 个经 hermes-pack.yaml 钉版安装
- Provider Status：多账号配额显示、低配额轮换、Grok/Codex OAuth
- personal/public 双树：public 限定在 Hermes 插件 SDK 契约内
- 从同一规范源生成两个版本并带一致性检查（Voice Gate）

## 适用场景

- 在状态栏监控各 LLM provider 的配额并自动轮换密钥
- 长会话中审批 agent 对记忆的写入
- 给 Hermes 会话加自定义外观、置顶与自动滚动

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Plugins for Hermes Desktop: provider limits, long sessions, feeds, memory, the Windows desktop itself, and the agen
> L9:  Type: Plugin pack
> L51: **public/** is the catalog edition. These builds stay inside the Hermes plugin SDK (`ctx.register*`, `host.state` /

## 星数曲线

```mermaid
xychart-beta
    title "apoapostolov/hermes-agent-awesome-plugins 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 58 --> 74
    line [59, 60, 62, 63, 64, 65, 68, 67, 68, 69, 71, 73, 73]
```

2026-11-28 59 → 2026-12-27 73（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6d00041f5918` · [字段定义](../../DATASET.md)*
