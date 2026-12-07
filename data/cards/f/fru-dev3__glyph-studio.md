# fru-dev3/glyph-studio

⭐ 38 · Swift · MIT · 推送 2026-11-30 · [GitHub](https://github.com/fru-dev3/glyph-studio) · [官网](https://glyph.fru.dev/bot) · 组织维护

**本地优先的个人 AI 代理桌面应用（macOS）**

Glyph 家族中的 macOS 原生代理应用：与本地代理对话，每条回复显示引用的编号来源，未经确认不保存内容。读取本机 vault 及 Glyph 系列应用（Well、Time、Jot、CRM、Omega）的数据；vault 对应用只读，代理通过 Glyph Engine 写入并支持撤销。用 Swift/SwiftUI 构建，需 macOS 26，提供 .dmg 安装包与源码构建方式，并附带演示数据 vault。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复带编号引用来源，确认后才保存到 vault
- vault 对应用只读，代理经 Glyph Engine 写入并支持 Undo
- 读取 Well/Time/Jot/CRM/Omega 等 Glyph 应用数据
- 提供虚构数据的 demo vault 供试用

## 适用场景

- 在 Mac 上以本地优先方式运行个人 AI 代理
- 让代理读写个人 CRM、目标与笔记数据且可撤销
- 用 demo vault 试运行而无需真实数据

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L9:  The agentic harness of the Glyph family, native on the Mac.
> L15: Chat with your agents. Each reply shows what it read (numbered, cited) and what it asks to save,
> L18: Replies render Markdown. Your vault is read-only to the app; agents save to it through Glyph Engine,

## 星数曲线

```mermaid
xychart-beta
    title "fru-dev3/glyph-studio 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-18", "2026-11-29", "2026-12-07"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 38, 38]
```

2026-11-02 37 → 2026-12-07 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4c357f05e0de` · [字段定义](../../DATASET.md)*
