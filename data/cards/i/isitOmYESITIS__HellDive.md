# isitOmYESITIS/HellDive

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/isitOmYESITIS/HellDive) · 组织维护

**隐私优先的 Windows 桌面 AI 助手，OpenAI Skydive 的开源替代**

计划中的 Windows 桌面 AI 助手项目：目标功能覆盖语音、屏幕理解、视觉叠加与桌面自动化，宣称模型无关、零遥测。技术栈为纯 Rust 后端（tokio、Windows.Graphics.Capture + D3D11、UI Automation、SendInput、键盘/鼠标钩子、WASAPI）加 Tauri v2 + SolidJS 前端，安装器计划使用 WiX MSI 与 NSIS。当前处于规划阶段，仓库仅含主计划文档与四人团队分工，尚无可运行代码。面向 Windows 10 (2004+)/11 x86_64，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 定位为 OpenAI Skydive 的开源替代，模型无关、零遥测
- 纯 Rust 后端：屏幕捕获（Graphics.Capture + D3D11）、UI Automation、键盘/鼠标钩子
- Tauri v2 + SolidJS + Tailwind CSS v4 桌面 GUI，WiX MSI 与 NSIS 安装器
- 含主计划文档与 4 人团队分工、M0–M5 里程碑矩阵

## 适用场景

- 在 Windows 上通过语音与视觉叠加操控桌面应用
- 关注隐私、不希望遥测数据的本地桌面自动化
- 以 computer-use 方式让模型理解并操作屏幕内容

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Open-source, model-agnostic, privacy-first Windows alternative to OpenAI Skydive.**
> L7: > **Status:** Planning phase — repository initialized with the master plan and 4-person team split.
> L17: - **Backend / Brain:** Pure Rust (`tokio`, `Windows.Graphics.Capture` + D3D11, UI Automation, paced `SendInput`, `W


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1882cd59800a` · [字段定义](../../DATASET.md)*
