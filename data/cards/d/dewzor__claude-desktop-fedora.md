# dewzor/claude-desktop-fedora

⭐ 266 · Shell · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/dewzor/claude-desktop-fedora) · [官网](https://copr.fedorainfracloud.org/coprs/dewzor/claude-desktop/) · 个人维护

**把 Anthropic 官方 Linux 版 Claude Desktop 打包为 Fedora 原生 RPM**

从 Anthropic 官方 Linux x86_64 构建重新打包出 Fedora 原生 RPM 的脚本与打包工程：构建脚本校验签名 apt 索引、SHA256 与 ELF 模块后用 rpmbuild 生成 RPM，载荷不修改。支持 Claude Code 集成终端、Cowork、MCP、Chromium 沙箱（setuid 4755）与系统托盘；另提供 COPR 包 claude-desktop-builder 实现每日自动检查更新。仅支持 x86_64，针对 Fedora 43/44/45 测试，Claude Desktop 本体为闭源专有软件，本仓库仅做打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从官方签名 apt 索引下载并逐级校验（GPG 指纹、SHA256、ELF 检查）后生成 RPM
- 支持 Claude Code 终端、Cowork、MCP 与 .mcpb/.dxt/.skill 文件关联
- COPR 包提供每日 systemd timer 自动重打包更新
- Chromium 沙箱保持启用，无 app.asar 修改

## 适用场景

- 在 Fedora 45/44/43 上以原生 RPM 方式安装 Claude Desktop
- 通过 COPR 自动跟随 Anthropic 官方更新
- 在 Fedora 上配置 MCP 服务器与 Claude Code 会话

## 场景标签

 · 领域:桌面工具/应用打包分发

## 证据(README 行号)

> L3: Install **Claude Desktop on Fedora 45** as a native RPM, built from Anthropic's **official Linux x86_64 build**. Unm
> L7: > Unofficial packaging. Anthropic ships the app; this repo only rewraps it for `dnf`. If you hit a packaging bug, op
> L31: `claude-desktop-builder` is a small MIT-licensed package. It does not contain Claude Desktop, and it never will. Cl

## 星数曲线

```mermaid
xychart-beta
    title "dewzor/claude-desktop-fedora 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 232 --> 269
    line [235, 236, 238, 243, 246, 248, 249, 251, 252, 253, 254, 256, 260, 263, 264, 266]
```

2026-11-18 235 → 2026-12-17 266（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ba40c20f627a` · [字段定义](../../DATASET.md)*
