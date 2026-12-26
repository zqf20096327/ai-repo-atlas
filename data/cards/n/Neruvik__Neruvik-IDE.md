# Neruvik/Neruvik-IDE

⭐ 4 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Neruvik/Neruvik-IDE) · [官网](https://neruvik.github.io/Neruvik-IDE/) · 个人维护

**开发者用的 Rust 原生桌面 IDE，集成编辑器、Git、数据库与 AI agent**

用 Rust 和 egui 编写的原生桌面 IDE，单个二进制、GPU 渲染，无 Electron/Chromium。功能覆盖语法高亮编辑、语言服务器补全与诊断、Git 历史图与 PR/MR 审查、集成终端、SQL/HTTP/Elasticsearch 客户端。AI 部分通过驱动用户已安装的 Claude Code 或 Codex CLI 提供问答、计划与受控编辑，改动以 diff 呈现并可回退。语言服务器依赖 PATH 上的外部工具，完整功能需另行安装；项目处于早期开发阶段。提供 macOS/Windows 安装包与 Linux AppImage，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 Rust 二进制、egui GPU 渲染，无 Electron
- 驱动已安装的 Claude Code/Codex CLI，编辑以 diff 审查且可回退
- Git 历史图、PR/MR 审查、SQL/HTTP/Elasticsearch 客户端内置
- 提供三平台预构建二进制与语言服务器安装脚本

## 适用场景

- 在一个窗口里完成编辑、Git 操作与数据库查询
- 在 IDE 内以可控方式使用 Claude Code/Codex 做代码修改
- 关注启动速度与内存占用的桌面开发环境选择

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  Editor, language servers, Git, databases and an AI agent in one window, written in Rust. No Electron, no Chromium.
> L18: Neruvik is a native desktop IDE written in Rust and built with egui. It brings an editor, project navigation, Git, 
> L26: - **An AI agent you stay in control of.** Neruvik drives the Claude Code or Codex CLI you already use. Proposed edi

## 星数曲线

```mermaid
xychart-beta
    title "Neruvik/Neruvik-IDE 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `fa01d44f3cf1` · [字段定义](../../DATASET.md)*
