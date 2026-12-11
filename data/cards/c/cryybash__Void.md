# cryybash/Void

⭐ 43 · Nim · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/cryybash/Void) · 个人维护

**终端 Vim 风格文本编辑器，内置可逐条审批的本地编程 agent**

用 Nim 从零构建的终端文本编辑器，提供 Vim 动作/操作符、多标签缓冲、内置 shell 面板、模糊文件查找、正则搜索替换、崩溃恢复与 29 种语言语法高亮。Nim 构建为静态二进制，Python 构建（void-py）仅依赖标准库作为参考实现保留。特色机制是 Arwen 本地编码 agent：读取打开的缓冲区，所有修改以变更形式供用户接受或拒绝；模型由用户自带，编辑器本身不带模型。声明无遥测、无网络调用。项目自述为进行中的工作，功能仍在演进。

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

- Arwen 本地编码 agent，每次修改需用户接受或拒绝（A/Y/r/R/S/Q）
- Vim 动作与操作符一致性经 558 个用例对照真实 Vim 校验
- Nim 构建输出静态二进制，无运行时依赖；Python 构建仅用标准库
- 崩溃日志恢复（:recover）与无遥测、无网络调用的隐私设计

## 适用场景

- 在终端里用 Vim 按键编辑并管理多标签文件
- 编辑中调用本地模型辅助改代码并逐条审批改动
- 需要无遥测、离线运行的终端编辑环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Void is a terminal-native text editor built from scratch. Although inspired by Vim/Neovim, it does not aim to clone
> L58: - **Arwen, a local coding agent** — `Ctrl+A` opens her panel. She sees your open buffers live; her edits arrive as 

## 星数曲线

```mermaid
xychart-beta
    title "cryybash/Void 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-29 43 → 2026-12-11 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6d3b06566992` · [字段定义](../../DATASET.md)*
