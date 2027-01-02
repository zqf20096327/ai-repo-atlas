# stellarfeline/delvewright

⭐ 15 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/stellarfeline/delvewright) · 个人维护

**AI Minecraft 冒险地图生成器：提示词进，可玩 RPG 地下城数据包出**

以 Claude Code 插件（skill）形式分发：用户输入创意提示，agent 分阶段写出 schema 校验的 JSON 战役文档（世界、NPC、职业、任务、对话），经设计确认门后由 Rust 编译器 delvec 生成原版数据包。内置多重机器验证：静态分析、命令树解析、338 项 PackTest、mineflayer 机器人通关关键路径，拒绝项以 DW 代码命名原因。首次运行需 git、Python 3.11+ 与 Docker Compose v2，出图依赖外部图像/翻译服务密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 战役文档为 DSL 形式，同一文档与种子可字节级复现构建结果
- 四道验证关：schema 静态分析、命令解析、PackTest、bot 实机通关
- 支持 Google Gemini 或 Ideogram 生成设计参考图，翻译服务可选
- 以 Claude Code 插件市场命令安装，一条命令构建、检查并本地开服

## 适用场景

- 给自己和朋友生成一个带任务与 NPC 的可玩 RPG 地下城
- 在交付前用机器验证确认地图可通关、无错误命令
- 以战役文档为记录复现或修改同一张地图

## 场景标签

 · 领域:游戏内容生成工具

## 证据(README 行号)

> L5: **Delvewright is an AI Minecraft adventure map generator: it turns a creative prompt into a story-driven RPG dungeon
> L27: The first run sets up its own toolchain. After that it stops for you twice: once before it starts, in one message a
> L63: A campaign is written in stages, each a schema-checked JSON document conditioned on the ones before it: the world, 

## 星数曲线

```mermaid
xychart-beta
    title "stellarfeline/delvewright 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `368eaa62ec34` · [字段定义](../../DATASET.md)*
