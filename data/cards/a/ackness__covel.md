# ackness/covel

⭐ 94 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护 · 中文 README

**开源 agentic AI 角色扮演框架：插件化 AI 跑团与视觉小说工作室**

Covel 是可玩的 AI RPG 工作室兼开源框架，NPC 关系、年鉴传说、任务、背包、故事记忆随回合演进。机制上分为内核、插件包、世界包三层：插件以版本化契约声明能力（agent/function 运行时、UI、事件），世界包经 WorldData 协议打包传说与规则。支持 Stage 视觉小说与 Read 文本两种视图。处于 Early access（v0.0.58），API 与数据格式可能变更；提供 macOS/Windows 未签名桌面构建、源码与 Docker 方式（需 Node 26.13.1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可组合插件运行时：LLM agent、确定性函数、UI 面板以契约驱动组装
- 内置 RPG 机制：预掷骰检定收据、自动任务日志、NPC 好感度（均可选插件）
- 可移植世界包：一个 WorldData 导入协议承载传说、角色、规则与媒体
- 支持 OpenAI/Anthropic/DeepSeek/Qwen 模型槽位，自带 zh-CN/en-US/ru-RU 界面

## 适用场景

- 用 AI 主持人跑互动文字冒险或跑团
- 创作可分享的世界设定包给其他玩家游玩
- 以插件扩展自定义 RPG 机制或叙事代理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A modular, agent-driven AI RPG framework and playable studio. Compose mechanics with plugins; ship settings as por
> L36: - 🔌 **Bring your own model** — OpenAI / Anthropic / DeepSeek / Qwen model slots. Local-first: SQLite on disk; Web m

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 70 --> 96
    line [72, 73, 74, 75, 76, 77, 78, 80, 81, 82, 83, 84, 85, 87, 90, 91, 93, 94, 94]
```

2026-11-18 72 → 2026-12-17 94（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b24ee954fe84` · [字段定义](../../DATASET.md)*
