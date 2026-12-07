# jpzk/opensidian

⭐ 443 · JavaScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/jpzk/opensidian) · [官网](https://www.opensidian.org) · 个人维护

**开源跨平台 markdown 笔记应用，兼容 Obsidian 仓库格式**

基于 Rust + Tauri v2 的开源（GPLv3）markdown 个人知识管理工具，支持关系图谱、canvas 与社区插件，兼容 Obsidian vault 格式与社区主题/插件生态；README 自述为对 Obsidian 的 clean-room 功能克隆，不含其代码，且与 Obsidian/Dynalist 无关联。隐私优先取向：社区插件默认关闭（restricted mode），插件运行程序需逐次弹窗授权并记录 sha256，密钥存入系统 keyring。当前处于活跃开发期，Linux 寻求发行版维护者。提供 AppImage/Flatpak/RPM/DEB/dmg 安装包与源码、Nix 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Obsidian vault 与大部分社区主题/插件
- 插件默认 restricted mode，程序启动需弹窗授权并校验 sha256
- 下载经 SHA256 + GPG 签名 + GitHub artifact attestation（SLSA）三重校验
- Linux 提供 AppImage/Flatpak/RPM/DEB 五种格式（x86_64 与 aarch64）

## 适用场景

- 在 Linux/macOS 上用开源工具管理 markdown 笔记库
- 复用现有 Obsidian vault 与社区主题/插件
- 对插件权限与密钥存储有隐私要求的个人知识管理

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: Open-source and non-profit under GPLv3, vault-compatible cross-platform markdown notes app. It's based on Rust + Tau
> L220: opensidian was built predominantly with AI models. Nearly all of the code, the design docs, and this README were w

## 星数曲线

```mermaid
xychart-beta
    title "jpzk/opensidian 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 280 --> 457
    line [294, 362, 375, 381, 382, 383, 386, 389, 391, 393, 397, 399, 404, 406, 410, 412, 417, 419, 421, 423, 428, 431, 432, 439, 440, 443]
```

2026-11-07 294 → 2026-12-07 443（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e809dc370a93` · [字段定义](../../DATASET.md)*
