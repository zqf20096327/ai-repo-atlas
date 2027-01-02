# linqiuyan22/cyber-handheld

⭐ 10 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/linqiuyan22/cyber-handheld) · 个人维护 · 中文 README

**给家机 Agent 在电脑里操控安卓模拟器的本地控制底座**

运行在 Windows 本机的安卓模拟器控制底座与本地 HTTP 常驻服务（play.py serve）：提供毫秒级 IPC 截屏、DirectML GPU OCR、SoM @编号视觉标注、公开攻略 Wiki 抓取、本机条件快环、复盘笔记与可选《明日方舟》插件。采用快慢双环分工：用户自备的多模态模型/Agent 负责看屏与决策，本机负责高速感知与执行；仓库不包含聊天前端、人设提示词或记忆系统。需自备 MuMu 模拟器 12/15 的 Windows 电脑，项目处于 v0.2 早期预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 11–17ms MuMu IPC 截屏与 360ms DirectML GPU OCR
- 通用 SoM @编号标注与方舟 3D 合法格叠加
- ~4Hz watch_and_act 本机条件快环与复盘记忆
- 预置 5 家公开 Wiki 攻略源与 SafetyGuard 支付词拦截

## 适用场景

- 让家机 Agent 自己看屏、查攻略、玩明日方舟
- 组合模拟器功能实现追番陪聊、逛社区等日常 App 场景
- 把本地控制服务挂到已有 Agent/MCP 工具链上复用

## 场景标签

`OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: |**本仓库提供什么**|运行在 Windows 本机的安卓模拟器控制底座 + 本地 HTTP 常驻服务（`play.py serve`）+ 配套工具链：高速截屏、GPU OCR、视觉标注（SoM / 地形合法格）、公开攻略抓取、
> L32: > **家机负责决策，本机负责高速感知与执行。**
> L101: > **如何接入你自己的家机？** 两种方式任选：① 在 `config.yaml` 填写 OpenAI 兼容多模态模型 API 或自定义 HTTP 游戏通道，直接通过 CLI 调用；② 保持 `play.py serve --

## 星数曲线

```mermaid
xychart-beta
    title "linqiuyan22/cyber-handheld 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 8, 9, 10, 10]
```

2026-12-26 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `89152284c430` · [字段定义](../../DATASET.md)*
