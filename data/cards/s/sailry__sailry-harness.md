# sailry/sailry-harness

⭐ 584 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sailry/sailry-harness) · [官网](https://sailry.dev) · 组织维护 · 中文 README

**为 Go 开发者提供纯 Go 实现的 AI agent 运行时与原生应用 SDK**

以 Go 库形式提供的 AI agent 基础运行时：包含多 Bot 与群组编排（按角色的指令与私有技能）、原生 GPU 桌面基础（无 Electron）、Flutter 移动端控制器、端到端加密的 libp2p P2P 远程控制（6 位配对码与中继回退），以及公开的 Go、Flutter、QuickJS 插件 SDK。可独立作为基础应用运行，也可支撑下游 AI 产品；自带浏览器/桌面自动化、OCR、网页搜索、记忆等通用模块。API 处于早期预览阶段，发布以库的 SemVer 标签为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go agent 运行时与多 Bot/群组编排，每 Bot 独立指令与技能
- 原生 GPU 桌面（Metal/D3D11/OpenGL），无 Electron/Node.js
- 端到端加密 libp2p P2P 远程与移动控制，6 位配对加中继回退
- 公开 Go Desktop / Node / Flutter / QuickJS 插件 SDK 与扩展点

## 适用场景

- 用 Go 构建自己的原生 AI 桌面或移动应用
- 在宿主机运行无头 Host，通过手机远程控制 agent
- 搭建多 Bot 并行协作的工作台并接入自有模型目录

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, pure-Go AI agent runtime, multi-Bot engine, and native app SDK.
> L23: **Sailry Harness** (`github.com/sailry/sailry-harness`) provides the shared **pure-Go agent runtime, multi-Bot & Gr
> L64: Downstream products use the public `sdk/` and `apps/mobile/` packages. Packages under `internal/` are not public AP

## 星数曲线

```mermaid
xychart-beta
    title "sailry/sailry-harness 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 575 --> 585
    line [576, 577, 578, 579, 580, 584, 584]
```

2026-12-12 576 → 2027-01-02 584（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `43952a1ca417` · [字段定义](../../DATASET.md)*
