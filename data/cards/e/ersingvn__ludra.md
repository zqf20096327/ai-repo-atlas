# ersingvn/ludra

⭐ 23 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/ersingvn/ludra) · 个人维护

**为 AI agent 设计的 2D/3D 游戏引擎：JSON 场景+自测试**

面向 AI agent 工作流的游戏引擎：场景以纯 JSON 描述，每个诊断错误附带可执行的修复建议，agent 可通过确定性 headless 仿真自行游玩和验证游戏。核心命令链覆盖 new/check/play/test/review/solve/fuzz/build，支持截图检查、录制的游玩会话回放，最终产出单个 HTML 文件发布到 itch.io 等网页平台。配套 Ludra Studio 桌面应用供人类与 agent 协作编辑同一份场景文件。要求 Node.js 22.18+，v0.99 早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 场景为纯 JSON，错误带 JSON 路径和具体 fix
- 确定性 fixed-step 仿真支持 headless 游玩与脚本化测试断言
- review 命令检测未完成/不公平/可读性问题（帧级时序、随机游玩崩溃、对比度）
- build 将整个游戏打包为单个 HTML 文件

## 适用场景

- 让 Claude Code 等 agent 按描述生成并自测 2D/3D 游戏
- 对 agent 生成的游戏做客观的可玩性与完成度检查
- 在浏览器发布键盘/手柄/触屏可玩的 HTML 游戏
- 人类与 agent 协作编辑同一份游戏场景文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **The game engine built for AI agents.**
> L13: Unity, Unreal and Godot are designed for humans clicking around an editor. Ludra is designed for an agent like Clau
> L26: > **Status:** early (v0.99). 3D games with Three.js and Rapier 3D, including any glTF model with skeletal animation

## 星数曲线

```mermaid
xychart-beta
    title "ersingvn/ludra 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-14", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-21 21 → 2026-12-20 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0805bd159f0f` · [字段定义](../../DATASET.md)*
