# johannhartmann/cubase-mcp

⭐ 24 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/johannhartmann/cubase-mcp) · [官网](https://johannhartmann.github.io/cubase-mcp/) · 组织维护

**让 AI 助手直接编辑 Cubase 工程的 MCP 扩展**

运行于 Cubase Pro 16 内部的 VST3 扩展，通过 MCP 协议（127.0.0.1:7720）接入本机已装的 AI 助手（Claude、ChatGPT、Gemini、Codex 等）。助手可读写 MIDI 音符、编辑轨道与时间线、渲染片段供回听、执行撤销，改动实时作用于打开的工程。菜单栏应用/托盘伴生程序记录每项改动的范围并支持回退，权限设置分只听/可回退改动/全部三档并可暂停。实现基于对 Cubase 内部函数的逆向工程，官方未记录的内部接口可能随版本更新失效，与 Steinberg 无官方关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 助手实时读写 MIDI、轨道、混音与自动化，改动可用伴生程序回退
- 32 个内置 skills 教助手按制作人方式工作（混音判断、低音线写作等）
- 权限分级（only listen / change with a way back / everything）与一键暂停
- 支持渲染片段回听与盲听对比，导出混音、stems、MIDI 与响度检查

## 适用场景

- 用自然语言让助手在打开的 Cubase 工程里写旋律、编排、混音
- 对多个编曲/混音版本做盲听对比并让助手执行选择
- 导出混音、分轨与发行文件前做响度检查

## 场景标签

 · 领域:音乐制作/AI 工具

## 证据(README 行号)

> L9: Cubase MCP is an extension that runs inside Cubase 16. It works with the assistants you already use on your computer
> L26: - **Cubase 16** — Pro, Artist or Elements (Expression Maps need Pro). Cubase 15 is
> L169: Cubase MCP is a VST3 extension that Cubase loads as a Project Plug-in. It uses Cubase's own internal project and e

## 星数曲线

```mermaid
xychart-beta
    title "johannhartmann/cubase-mcp 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 26
    line [4, 5, 6, 8, 9, 12, 13, 20, 23, 24, 24]
```

2026-12-17 4 → 2027-01-02 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `22f1e2b26da9` · [字段定义](../../DATASET.md)*
