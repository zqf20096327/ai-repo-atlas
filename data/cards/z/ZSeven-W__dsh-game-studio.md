# ZSeven-W/dsh-game-studio

⭐ 1,198 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ZSeven-W/dsh-game-studio) · [官网](https://finiking.github.io/dsh-games/wall/) · 个人维护 · 中文 README

**用一句话生成可玩小游戏的 agent 插件：预览、AI 配图、一键发布**

面向 DSH/Codex/Claude 等 agent 宿主的插件，提供 16 个工具：从一句话描述基于 2D（collector）或 3D voxel（three.js）模板生成可玩游戏，在沙箱侧边栏实时预览；通过 OpenAI 图像 API 或 Codex CLI 按槽位生成候选美术素材，消费前出成本审批卡；无头 Chrome 自动试玩报告帧率与报错；每次改动存版本可回滚；导出单文件离线 HTML、小于 4MB 的微信小游戏包，经 gh CLI 发布到 GitHub Pages，或经 cloudflared 生成临时分享链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 agent 工具覆盖生成、试玩、配图、版本与发布全流程
- 两种模板：2D 俯视与 3D voxel（three.js），按描述重塑角色、规则、关卡
- AI 配图消费前需审批，支持参考图与 OpenAI 兼容网关
- 导出零网络请求的离线 HTML 与微信小游戏目录（含 TapTap H5/微信设备模拟器）

## 适用场景

- 用一句话快速生成一个可玩的小游戏并立即试玩
- 给代码绘制的角色换上 AI 生成的美术素材
- 把做完的游戏一键发布到 GitHub Pages 或导出为微信小游戏

## 场景标签

`代码生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Describe a small game in one sentence — play it in the DeepSeek Harness sidebar or build it in Codex / Claude Code 
> L21: Ask the agent for a game in plain words — "a 3D game: a red panda collects bamboo shoots in a forest and dodges wil
> L62: |`game_studio_create`|Create a playable game from the `collector` (2D) or `voxel` (3D) template, build it and show 

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/dsh-game-studio 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 463 --> 1264
    line [529, 546, 553, 561, 569, 575, 585, 593, 713, 776, 815, 853, 913, 950, 981, 994, 1008, 1060, 1086, 1099, 1121, 1145, 1162, 1178, 1198, 1198]
```

2026-11-12 529 → 2026-12-11 1,198（+669）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f6cde919eda1` · [字段定义](../../DATASET.md)*
