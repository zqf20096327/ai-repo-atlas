# Inparsian/gray-meadows-shell

⭐ 22 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Inparsian/gray-meadows-shell) · [官网](https://gray-meadows.inpr.sn) · 个人维护

**基于 GTK4 的 Hyprland 桌面 shell，内置 AI 助手**

作者个人的 Hyprland 桌面 shell，使用 Rust 与 C++ 基于 gtk4 和 gtk4-layer-shell 从零重写（原版为 TypeScript + JSX 的 AGSv2）。功能包括工作区管理的状态栏、通知/音量 OSD、基于 cliphist 与 wl-clipboard 的剪贴板管理、带搜索权重学习的应用启动器（支持网页搜索、shell 命令、Qalculate 计算器）、右侧通知/音频/日历/天气侧栏、左侧 Google Translate、取色器、OpenAI/Gemini 驱动的 AI 助手及录屏集成。作者声明版本已视为 stable。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GTK4 + gtk4-layer-shell 构建的 Hyprland 桌面 shell，Rust/C++ 重写
- 应用启动器记录最常启动应用并加权排序
- 集成 OpenAI/Gemini 驱动的 AI 助手
- 剪贴板管理、OSD、日历、天气等桌面组件

## 适用场景

- 为 Hyprland 提供一套完整的桌面 shell 组件
- 在桌面左侧栏调用 AI 助手
- 集中管理通知、音量、剪贴板与录屏

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: My personal stand-alone Hyprland desktop shell using gtk4 and gtk4-layer-shell, re-written from scratch in Rust and
> L56:  - Integrated AI assistant powered by OpenAI/Gemini

## 星数曲线

```mermaid
xychart-beta
    title "Inparsian/gray-meadows-shell 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 23
    line [21, 20, 21, 22, 22]
```

2026-12-02 21 → 2026-12-31 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `98410bd4c77d` · [字段定义](../../DATASET.md)*
