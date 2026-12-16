# jpzk/opensidian

⭐ 486 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/jpzk/opensidian) · [官网](https://www.opensidian.org) · 个人维护

**开源隐私优先的 markdown 笔记应用，兼容 Obsidian vault**

基于 Rust + Tauri v2 的跨平台 markdown 笔记应用，GPLv3 开源非盈利，是对 Obsidian 的 clean-room 功能复刻（不含其代码），兼容 Obsidian vault、主题与社区插件生态。安装覆盖 Linux（AppImage/Flatpak/RPM/DEB，x86_64 与 aarch64）、macOS（dmg/zip）与 Windows（安装器/便携版），并提供 AUR、Nix flake 与源码构建。附带 SHA256/GPG 签名验证与 GitHub artifact attestation 验证流程；社区插件默认关闭（restricted mode），插件运行程序时弹出授权对话框并记录 sha256。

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

- 兼容 Obsidian vault、社区主题与插件生态
- 三平台安装包 + AUR/Nix flake/源码构建
- SHA256 校验、GPG 单密钥验证与 SLSA 构建溯源
- 插件 restricted mode 与程序启动授权对话框（sha256 记录）

## 适用场景

- 用开源替代方案管理 Obsidian 格式的 markdown 知识库
- 需要跨平台本地笔记应用且保留现有 vault/主题
- 对插件运行程序有细粒度授权与审计需求的场景

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: Open-source and non-profit under GPLv3, vault-compatible cross-platform markdown notes app. It's based on Rust + Tau
> L223: ## Community plugins

## 星数曲线

```mermaid
xychart-beta
    title "jpzk/opensidian 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 382 --> 495
    line [391, 393, 397, 399, 404, 406, 410, 412, 417, 419, 421, 423, 428, 431, 432, 439, 440, 443, 444, 455, 463, 469, 476, 483, 486]
```

2026-11-17 391 → 2026-12-16 486（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `49fc0e9c8c6a` · [字段定义](../../DATASET.md)*
