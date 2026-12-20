# Aiden-ML/Vera-Harness

⭐ 92 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Aiden-ML/Vera-Harness) · [官网](https://vera.z-space.online) · 组织维护 · 中文 README

**模块化 Agent Harness：组合模型、工具、记忆与子智能体执行编码任务**

VERA 是一个模块化的 Agent Harness，终端、渠道与定时任务复用同一套 Python Runtime，按任务组合模型、工具、记忆、Subagent 与执行环境。能力覆盖项目文件检索、Bash/网页/MCP 工具、按角色委派子智能体、跨会话记忆（Hindsight bank）、confirm/yolo/human 三种执行模式与 Docker/Bubblewrap 沙箱、/plan 与 /goal 目标闭环、SQLite 收据与轨迹恢复，并支持微信扫码与飞书机器人远程接入。提供 Electron 桌面版（npx 启动）与源码安装两条路径，当前为 Alpha 版本。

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

- 模型、工具、记忆、Subagent 与执行环境按任务组合
- confirm/yolo/human 执行模式与用户配置的 Docker/Bubblewrap 沙箱
- 生命周期事件、SQLite 收据与核对后恢复机制
- 微信扫码、飞书应用机器人远程连接

## 适用场景

- 让智能体检查项目代码并给出实际验证结果
- 按角色配置子智能体分担不同编码任务
- 通过飞书机器人远程驱动本地编码任务

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: VERA 是模块化的 Agent Harness。终端、渠道与定时任务复用同一套 Python Runtime；模型、工具、记忆、Subagent 和执行环境按任务组合，状态观察与外部控制器围绕基础循环扩展。
> L19: |理解项目|`@` 搜索并添加项目文件，Skill 按需加载|
> L27: |远程使用|微信扫码、飞书应用机器人长连接|

## 星数曲线

```mermaid
xychart-beta
    title "Aiden-ML/Vera-Harness 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 35 --> 97
    line [40, 43, 55, 59, 64, 92, 91, 92, 92]
```

2026-12-04 40 → 2026-12-20 92（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `79e76e12426e` · [字段定义](../../DATASET.md)*
