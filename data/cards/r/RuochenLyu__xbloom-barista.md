# RuochenLyu/xbloom-barista

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RuochenLyu/xbloom-barista) · 个人维护 · 中文 README

**给 xBloom Studio 用户的 AI 咖啡师：拍豆袋生成冲煮方案并蓝牙下发**

面向 xBloom Studio 咖啡机的命令行工具与 AI 集成：通过 Claude Code 等支持 MCP 或 Skill 的 AI 工具读取豆袋照片与口味偏好，生成手冲参数（粉量、粉水比、注水段数、水温），经 BLE 蓝牙下发到咖啡机执行，并依据口味反馈调整后续方案。记录与配置存于本地 ~/.xbloom-barista/。要求 Mac/Linux、Python 3.12+，暂不支持 Windows；不接 AI 时仍可用内置 60 套方案与社区配方检索功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍豆袋照片生成个性化冲煮方案并蓝牙下发到 xBloom Studio
- 内置 60 套起点方案，xbar community 可检索导入 2,000+ 官方与社区配方
- 以 Skill/MCP 形式接入 Claude Code、Codex、Antigravity 等工具
- 本地存储豆子、冲煮记录与口味反馈于 ~/.xbloom-barista/

## 适用场景

- 换新豆子时拍照生成适合这支豆的手冲参数
- 根据上一杯的酸甜苦反馈让 AI 调整下一杯研磨与水温
- 不接 AI，直接用内置或社区配方驱动 xBloom Studio 冲煮

## 场景标签

 · 领域:消费硬件/AI助手

## 证据(README 行号)

> L8: 给 xBloom Studio 用的 AI 咖啡师。拍一张豆袋，说说今天想喝什么，它来挑方案，再通过蓝牙发到咖啡机。
> L86: 不用安装，也不用接 AI。仓库内置 60 套涵盖经典流派、冠军思路、产区与冰手冲的起点方案（按豆子和场景挑 · 完整目录），也支持用 `xbar community` 联网检索和导入 xBloom 官方与社区的 2,000+ 公开

## 星数曲线

```mermaid
xychart-beta
    title "RuochenLyu/xbloom-barista 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `05cc81be5006` · [字段定义](../../DATASET.md)*
