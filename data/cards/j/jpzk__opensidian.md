# jpzk/opensidian

⭐ 535 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jpzk/opensidian) · [官网](https://www.opensidian.org) · 个人维护

**隐私优先的开源 Markdown 笔记应用，兼容 Obsidian 仓库**

基于 Rust + Tauri v2 的跨平台 Markdown 笔记应用，GPLv3 开源、非营利，是 Obsidian 的 clean-room 功能复刻（不含其代码），可直接打开 Obsidian 仓库。提供图谱、画布与社区插件机制：插件默认关闭，每个仓库默认处于受限模式，插件运行程序前弹原生对话框要求授权，并按文件 sha256 记录授权状态。Linux（AppImage/Flatpak/RPM/DEB）、macOS（dmg/zip）、Windows（安装包/便携版）均提供预编译发布物，含 SHA256 与 GPG 签名、SLSA 构建来源证明。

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

- clean-room 复刻 Obsidian 行为，直接兼容 Obsidian 仓库与社区主题
- 插件受限模式：默认不运行社区插件代码，程序启动前逐个授权并记录 sha256
- 下载校验链：SHA256SUMS + GPG 签名 + GitHub artifact attestations（SLSA）
- 支持 AppImage/Flatpak/RPM/DEB/dmg/安装包与 AUR、Nix flake 安装

## 适用场景

- 在开源替代品中继续使用现有 Obsidian 仓库
- 对笔记数据有隐私与本地化要求的桌面用户
- 需要插件运行权限可控的笔记环境

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: Open-source and non-profit under GPLv3, vault-compatible cross-platform markdown notes app. It's based on Rust + Tau
> L223: ## Community plugins

## 星数曲线

```mermaid
xychart-beta
    title "jpzk/opensidian 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 412 --> 546
    line [423, 428, 431, 432, 439, 440, 443, 444, 455, 463, 469, 476, 483, 486, 489, 493, 494, 496, 505, 507, 509, 512, 516, 519, 525, 529, 535]
```

2026-12-01 423 → 2026-12-30 535（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a8aaed78da98` · [字段定义](../../DATASET.md)*
