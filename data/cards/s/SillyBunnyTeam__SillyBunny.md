# SillyBunnyTeam/SillyBunny

⭐ 177 · JavaScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/SillyBunnyTeam/SillyBunny) · 组织维护

**面向角色扮演 AI 聊天与故事写作的 SillyTavern 分支前端**

SillyBunny 是 SillyTavern 的非官方分支，运行 Bun，采用 libadwaita 风格设计，用于基于角色的 AI 角色扮演与故事写作。程序本身不内置模型，需连接在线 API 或本地模型。内置 Reisen/Tewi 助手、聊天内并行 agent 模板、角色扮演与对话两种聊天模式、角色/提示/世界书编辑器，SQLite 索引优化大库性能，角色卡脚本在无网络沙箱中运行。提供 Windows/Linux/macOS 安装脚本、Android APK 与官方 Docker 镜像，可直接导入 SillyTavern 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Bun 为默认运行时，SQLite 索引加速大角色/聊天库的读写与搜索
- 聊天内 agent：可用独立模型在主响应前后并行处理输出
- 角色卡脚本在无网络沙箱中运行，需用户确认后执行
- 支持导入 SillyTavern 数据与备份 ZIP

## 适用场景

- 自托管一个角色扮演 AI 聊天前端并接入自己的模型
- 从 SillyTavern 迁移现有角色、提示与聊天记录
- 在 Android 手机上运行本地角色聊天应用
- 用聊天内 agent 对主模型输出做后处理校对

## 场景标签

`聊天机器人` `AI 写作` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **SillyBunny is a free and open-source application for character-based AI roleplay and story writing with a libadwa
> L19: > SillyBunny does not come included with an AI model. You must connect a model of your choice: either through an on
> L71: - **Performance through Bun** — SillyBunny uses Bun as the default runtime on most supported platforms (SillyTavern

## 星数曲线

```mermaid
xychart-beta
    title "SillyBunnyTeam/SillyBunny 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 163 --> 175
    line [166, 167, 166, 164, 168, 170, 171, 174, 174]
```

2026-12-07 166 → 2027-01-02 174（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d0fb22e9460b` · [字段定义](../../DATASET.md)*
