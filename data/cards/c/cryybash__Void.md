# cryybash/Void

⭐ 43 · Nim · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/cryybash/Void) · 个人维护

**给 Vim 用户的终端编辑器：本地编码 agent 编辑需逐条确认**

用 Nim 从零重写的终端文本编辑器，提供 Vim 动作、模态编辑、多标签缓冲、内嵌 shell 面板、模糊文件查找、语法高亮、崩溃恢复、主题与自定义键位。另有本地运行的编码 agent Arwen：以面板形式展示修改，用户逐条接受或拒绝其编辑，模型在本机运行。提供 Nim 构建与 Python 构建两个版本共享一份配置；Nim 构建需 Nim 2.2.x 与 C 编译器从源码编译，Python 构建需 Python 3.11+。项目声明处于开发中状态，无遥测、无网络调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Vim 兼容性以 558 个用例对照真实 Vim 验证
- 本地编码 agent Arwen 的编辑以变更形式等待用户接受或拒绝
- 无遥测、无网络调用，状态数据存于本地 XDG 目录
- Nim 构建产出单个静态二进制，无运行时依赖

## 适用场景

- 在终端内以 Vim 键位编辑和管理多个文件
- 在编辑器内直接开 shell 面板执行命令
- 让本地 agent 辅助编码且每次修改需人工确认
- 注重隐私、不希望编辑器联网的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Void is a terminal-native text editor built from scratch. Although inspired by Vim/Neovim, it does not aim to clone
> L58: - **Arwen, a local coding agent** — `Ctrl+A` opens her panel. She sees your open buffers live; her edits arrive as 
> L78: - **Private by design** — no telemetry, no network calls; everything Void keeps about you lives owner-only in `$XDG

## 星数曲线

```mermaid
xychart-beta
    title "cryybash/Void 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-05"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-29 43 → 2026-12-05 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fe494ccdacbb` · [字段定义](../../DATASET.md)*
