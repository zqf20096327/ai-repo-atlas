# Ludo-AI/ludo-cli

⭐ 21 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Ludo-AI/ludo-cli) · [官网](https://ludo.ai/developers/cli) · 组织维护

**给游戏开发者和编码 Agent 用的游戏资产生成命令行工具**

从终端或编码 Agent 调用 Ludo AI 生成游戏资产：精灵与精灵表动画、图像、带绑定与动画的 3D 模型、视频、音效、音乐与语音；结果保存到本地磁盘并记录到资产日志，支持 Godot/Unity/TexturePacker 引擎导出。生成需注册账号与积分（credits），提供预算上限与 dry-run 费用预估；另含 32 个本地离线免费工具（切帧、度量、缩放、音频检查等），无需账号与 API key。命令、价格等由 API 规范生成，CLI 自带 npm 自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成精灵动画、3D 模型（含绑定）、视频、音效、音乐与语音
- 32 个离线免费工具，无需账号、API key 与积分
- --engine 导出 Godot/Unity/TexturePacker/Phaser 可用格式
- 预算控制（--max-credits/spending budget）与资产日志重放

## 适用场景

- 在终端为游戏项目生成并导出精灵表与动画
- 让 Claude Code/Cursor 等编码 Agent 通过 CLI 命令生成资产
- 本地离线批处理任意精灵表切片、缩放与音频信息检查
- 按积分预算批量并行跑多个生成任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate game assets with Ludo AI from your terminal or from a coding agent:
> L129: `ludo toolbox` holds tools that run on your machine: offline, with no account, no API key and no

## 星数曲线

```mermaid
xychart-beta
    title "Ludo-AI/ludo-cli 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 17 --> 22
    line [18, 20, 21, 21]
```

2026-12-04 18 → 2027-01-02 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bf65b097650e` · [字段定义](../../DATASET.md)*
