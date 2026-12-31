# jpzk/opensidian

⭐ 535 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/jpzk/opensidian) · [官网](https://www.opensidian.org) · 个人维护

**开源隐私优先的 markdown 笔记应用，兼容 Obsidian 仓库**

基于 Rust + Tauri v2 的跨平台 markdown 笔记应用，GPLv3 开源，支持 Obsidian vault 格式，功能覆盖知识图谱、canvas、Templater/Bases 核心插件、Vim 键绑定与社区插件（默认受限模式）。侧边栏提供可选的 Agent AI 聊天，使用用户自己的模型，修改笔记前需确认。提供 Linux/macOS/Windows 安装包及 SHA256 签名校验与 SLSA 构建 attestation。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 兼容 Obsidian vault 与多数社区主题，clean-room 重实现
- 侧边栏 Agent AI 聊天，使用用户自有模型，改动笔记前询问
- 社区插件默认受限模式，程序启动前弹出原生权限对话框并校验 sha256
- 提供 SHA256 签名校验与 GitHub artifact attestation（SLSA）

## 适用场景

- 在开源应用中维护 Obsidian 格式的个人知识库
- 用本地/自有模型在笔记侧边栏对话并代为编辑笔记
- 对下载文件做签名与构建来源校验后安装笔记应用

## 场景标签

`知识库管理` `知识图谱` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: Open-source and non-profit under GPLv3, vault-compatible cross-platform markdown notes app. It's based on Rust + Tau
> L8: - **Agent** is a new AI chat in the sidebar that works with your own model. It is off by default and asks before it 

## 星数曲线

```mermaid
xychart-beta
    title "jpzk/opensidian 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 418 --> 545
    line [428, 431, 432, 439, 440, 443, 444, 455, 463, 469, 476, 483, 486, 489, 493, 494, 496, 505, 507, 509, 512, 516, 519, 525, 529, 535, 535]
```

2026-12-02 428 → 2026-12-31 535（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9c3f9734d79b` · [字段定义](../../DATASET.md)*
