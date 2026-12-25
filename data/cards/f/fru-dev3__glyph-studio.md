# fru-dev3/glyph-studio

⭐ 38 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/fru-dev3/glyph-studio) · [官网](https://glyph.fru.dev) · 组织维护

**Mac 本地个人助理 Glyph 系列应用的下载与已退役 Bot 源码仓库**

该仓库提供 Glyph 系列应用的下载入口，并保留 Glyph Bot 的源码；Glyph Bot 已于 2026 年 12 月 23 日退役，1.4.8 为最终版本，代码以 MIT 许可保留。Bot 本体是与 Glyph 系列应用（Well、Time、Jot、CRM、Omega）交互的 Mac 原生聊天应用：回复带编号引用显示读取来源，保存操作需用户确认并支持 Undo，vault 对应用只读，数据本地存储。提供 dmg 安装包，也可用 Xcode 从源码构建。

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

- 回复带编号引用，保存需用户确认并支持 Undo
- vault 对应用只读，agent 通过 Glyph Engine 写入
- 本地运行，提供演示用示例 vault
- 提供签名公证的 dmg 安装包与源码构建路径

## 适用场景

- 在 Mac 上本地运行个人数据助理并下载 Glyph 系列应用
- 查阅已退役 Glyph Bot 的 MIT 源码
- 从源码自行构建并签名 Glyph Bot

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  The agentic harness of the Glyph family, native on the Mac.
> L15: Chat with your agents. Each reply shows what it read (numbered, cited) and what it asks to save,
> L18: Replies render Markdown. Your vault is read-only to the app; agents save to it through Glyph Engine,

## 星数曲线

```mermaid
xychart-beta
    title "fru-dev3/glyph-studio 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-25"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-26 39 → 2026-12-25 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `aaaa9a0eecfa` · [字段定义](../../DATASET.md)*
