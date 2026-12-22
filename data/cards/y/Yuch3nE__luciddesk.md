# Yuch3nE/luciddesk

⭐ 30 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Yuch3nE/luciddesk) · [官网](https://luciddesk.bbkingdom365.com) · 个人维护 · 中文 README

**开源 Windows 桌面整理工具，可交 AI Agent 协助管理**

用 Rust 与 Win32/Direct2D 构建的 Windows 桌面整理工具：以面板与标签收纳桌面图标（不移动磁盘原文件），支持按扩展名/关键字/正则自动分类、文件夹面板、Everything 搜索与 QuickLook 空格预览。提供内置 CLI 输出结构化 JSON，外部 AI Agent 通过复制提示词获得技能配置，可先 --dry-run 预览再应用修改。搜索与预览需另行安装第三方工具；支持 Windows 10 1809+/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面板式图标收纳与按扩展名/关键字/正则的自动分类，可一键整理并撤销
- 内置 CLI 输出 JSON，支持外部 AI Agent 通过技能配置控制桌面整理
- 修改前 --dry-run 预览，无需配置大模型或 API 密钥
- Everything 搜索与 QuickLook/PowerToys Peek 空格预览（需单独安装）

## 适用场景

- 把杂乱的 Windows 桌面图标按项目整理成面板
- 让 AI Agent 按指令自动整理桌面布局
- 在桌面直接浏览常用文件夹并快速搜索预览文件

## 场景标签

 · 领域:桌面工具/系统工具

## 证据(README 行号)

> L7: **把 Windows 桌面整理成顺手的工作区，也能交给 AI Agent 协助打理。**
> L27: LucidDesk 是一款免费、开源的原生 Windows 桌面整理工具。你可以用面板和自动分类规则收纳桌面图标，把常用文件夹直接摆在桌面上浏览，随时搜索并预览文件；也可以配合命令行或外部 AI Agent 安全地打理桌面布局。
> L73: |Agent 与命令行|支持通过内置 CLI 让外部 AI Agent 查看布局、预览整理方案并安全执行，或用脚本自动管理面板与备份|
> L110: - **开箱即用**：内置命令行工具和结构化 JSON 输出，无需在 LucidDesk 中配置大模型或 API 密钥。

## 星数曲线

```mermaid
xychart-beta
    title "Yuch3nE/luciddesk 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21 --> 31
    line [22, 23, 24, 25, 26, 27, 28, 29, 30]
```

2026-11-23 22 → 2026-12-22 30（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee91a59a8043` · [字段定义](../../DATASET.md)*
