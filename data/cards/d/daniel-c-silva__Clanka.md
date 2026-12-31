# daniel-c-silva/Clanka

⭐ 13 · Python · GPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/daniel-c-silva/Clanka) · [官网](https://clanka-eight.vercel.app) · 个人维护

**基于 Raspberry Pi 的表情 AI 机器人朋友项目**

一个处于早期阶段的机器人项目：在自设计底盘上构建可远程控制的 AI 伙伴，通过 Groq 驱动情感表达。README 提供机械设计图纸（链轮、底板、外壳）、接线图与扭矩计算，软件栈为 Raspberry Pi 上的 Flask 后端、Vite+React 前端、Arduino 控制步进电机。安装流程包括 pip 依赖、Groq API key 配置与 PostgreSQL 设置；待办事项显示动画表情、唤醒词与整机装配尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自设计底盘与接线图的机械设计文档
- Arduino Nano + NEMA 17 步进电机的电机控制
- Flask + PostgresSQL 后端与 Vite + React 前端
- 提供 Vercel 上的在线演示链接

## 适用场景

- 搭建一台可远程控制并表达情绪的机器人
- 复用其机械图纸与接线蓝图做自己的底盘
- 作为 Raspberry Pi + Arduino 机器人项目参考

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ## robot friend, still in the beginning of the begginings but Clanka is supposed to be an ai friend powered by Groq 
> L47: * **Microcontroller:** Arduino Nano (C++) — may migrate to Uno
> L48: * **SBC:** Raspberry Pi 3B (Python Backend)

## 星数曲线

```mermaid
xychart-beta
    title "daniel-c-silva/Clanka 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `22e3de30e1df` · [字段定义](../../DATASET.md)*
