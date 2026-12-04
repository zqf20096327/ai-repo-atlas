# Elevatormusic/hermes-warm-compaction

⭐ 80 · Python · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/Elevatormusic/hermes-warm-compaction) · 个人维护

**为 Hermes Agent 提供热缓存上下文压缩的插件**

作为 Hermes Agent 的 context engine 插件，在每次上下文压缩时让主模型在已缓存的前缀上续写交接摘要，服务器只需读取新增内容，从而缩短压缩耗时。插件仅使用 Hermes 文档化插件 API，不修改宿主代码；包含由代码生成的工作台账、模型回退摘要与仅台账摘要三级降级路径。可配置压缩阈值、尾部保留、摘要词数、提供商白名单等；要求 Hermes 特定版本与 Python 3.10，无第三方依赖。README 中的耗时与事实保留数据来自约 105K token 的合成会话测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主模型在缓存前缀上写交接摘要，服务器只读新增行
- 代码生成的工作台账：记录命令退出码与被改动文件
- 三级降级：warm 请求→模型回退→仅台账摘要
- 仅用文档化插件 API，无需修改 Hermes 宿主

## 适用场景

- 长会话中降低 Hermes Agent 自动压缩的等待时间
- 使用支持前缀缓存的 OpenAI 兼容服务器部署 agent
- 为小型本地模型配置带降级保护的压缩策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: `warm_compaction` is a context engine plugin for Hermes Agent. At each compaction, the main model writes the handof
> L18: It works on unpatched Hermes Agent. It uses documented plugin APIs only: no host patch, no subclass of the built-in

## 星数曲线

```mermaid
xychart-beta
    title "Elevatormusic/hermes-warm-compaction 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 64 --> 81
    line [68, 69, 65, 73, 74, 75, 76, 77, 78, 79, 80, 80]
```

2026-11-01 68 → 2026-12-04 80（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `667650b94410` · [字段定义](../../DATASET.md)*
