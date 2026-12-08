# getcmdr/cmdr

⭐ 248 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/getcmdr/cmdr) · [官网](https://getcmdr.com) · 个人维护

**macOS 双栏键盘驱动文件管理器，可选 AI 功能**

用 Rust+Tauri+（前端 Svelte/TypeScript）编写的 macOS 双栏文件管理器，提供键盘快捷键驱动的复制、移动、重命名、删除等文件操作。AI 功能默认关闭且完全可选：开启后提供自然语言搜索与智能选择，支持本地或云端模型，关闭 AI 即为常规双栏管理器。通过 Homebrew 或官网 DMG 分发，个人使用免费，商业使用需付费许可。目前仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双栏布局与键盘优先操作（Tab/F5-F8 快捷键）
- 可选的自然语言文件搜索与智能选择（本地/云端均可）
- AI 默认关闭，文件数据不离开 Mac 除非用户选择开启
- 提供 Apple silicon 与 Intel 的 DMG 及 universal 包

## 适用场景

- 在 macOS 上用键盘高效管理文件
- 用自然语言搜索和批量选择文件
- 寻找 Total Commander 风格的双栏管理器

## 场景标签

 · 领域:桌面工具/文件管理

## 证据(README 行号)

> L28: Then there is AI. With LLMs, some really cool features became possible that never were. I'm experimenting with addi
> L31: and (human-approved!) auto-organization coming soon. AI features are off by default, and both local and cloud AI ar
> L84: Cmdr is **source-available** under the Business Source License 1.1.

## 星数曲线

```mermaid
xychart-beta
    title "getcmdr/cmdr 星数(近 20 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 117 --> 257
    line [128, 129, 130, 132, 135, 137, 139, 140, 147, 152, 195, 208, 212, 222, 232, 239, 242, 244, 246, 246]
```

2026-11-10 128 → 2026-12-08 246（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb48597b7566` · [字段定义](../../DATASET.md)*
