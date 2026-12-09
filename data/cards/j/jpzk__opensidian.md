# jpzk/opensidian

⭐ 444 · Rust · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/jpzk/opensidian) · [官网](https://www.opensidian.org) · 个人维护

**跨平台开源 markdown 笔记应用，兼容 Obsidian vault**

基于 Rust + Tauri v2 的 GPL-3.0 开源 markdown 笔记应用，提供图谱、画布与社区插件功能，可直接打开 Obsidian vault。README 声明为 clean-room 功能克隆，不含 Obsidian 代码，与 Obsidian/Dynalist 无关联。安装途径覆盖 Linux（AppImage/Flatpak/RPM/DEB）、macOS（dmg/zip）与 Windows（安装器/便携版），附带 SHA256 签名验证与 SLSA 构建来源证明；社区插件默认处于受限模式，插件启动程序时经原生对话框确认并按 sha256 校验。主题标签含 ai，可见 README 未描述具体 AI 功能。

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

- 兼容 Obsidian vault，社区主题可直接使用（内置 AnuPpuccin/Material Gruvbox/Minimal/Solarized）
- 三平台安装包并提供 SHA256 + GPG 签名与 GitHub artifact attestation 验证流程
- 社区插件默认受限模式，程序启动经对话框确认并按文件 sha256 记录授权
- 支持 Flatpak/RPM/DEB/AppImage 与 Nix flake，可从源码构建

## 适用场景

- 在 Linux/macOS/Windows 上管理 markdown 笔记 vault
- 以开源替代路径打开既有 Obsidian vault 与社区主题
- 以受限模式运行社区插件并控制插件可启动的程序

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: Open-source and non-profit under GPLv3, vault-compatible cross-platform markdown notes app. It's based on Rust + Tau
> L3: # Opensidian

## 星数曲线

```mermaid
xychart-beta
    title "jpzk/opensidian 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 369 --> 450
    line [375, 381, 382, 383, 386, 389, 391, 393, 397, 399, 404, 406, 410, 412, 417, 419, 421, 423, 428, 431, 432, 439, 440, 443, 444]
```

2026-11-10 375 → 2026-12-09 444（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7452e81a3756` · [字段定义](../../DATASET.md)*
