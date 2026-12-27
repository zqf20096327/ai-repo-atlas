# Yuch3nE/luciddesk

⭐ 33 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Yuch3nE/luciddesk) · [官网](https://luciddesk.bbkingdom365.com) · 个人维护 · 中文 README

**给 Windows 用户的开源桌面图标整理面板工具**

用 Rust 与 Direct2D 构建的原生 Windows 桌面整理工具：以面板和标签收纳桌面图标（只记录显示分组，不移动磁盘文件），支持按扩展名/关键字/正则的自动分类与一键整理、桌面文件夹面板、Everything 搜索与 QuickLook/PowerToys Peek 空格预览。提供 CLI 与 Agent 技能机制，允许外部 AI Agent 通过 dry-run 预览与 JSON 输出安全地查看和调整桌面布局；大模型与 API 密钥不在本产品内配置。分发渠道包括 Microsoft Store、安装版与便携 ZIP，支持 Windows 10 1809+ 至 11 的 x64 系统。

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

- 桌面面板与自动分类只记录显示分组，不移动原始文件
- 内置 CLI 提供结构化 JSON 输出与 --dry-run 预览，供外部 AI Agent 调用
- 配合 Everything 搜索与 QuickLook/PowerToys Peek 空格预览（需单独安装）
- 支持备份恢复、7 种界面语言与商店/GitHub 双渠道分发

## 适用场景

- 把杂乱的桌面图标按项目归入面板分类收纳
- 在桌面直接浏览常用文件夹并用 Everything 搜索文件
- 让外部 AI Agent 通过 CLI 预览并代为调整桌面布局
- 更换电脑时迁移面板布局与设置

## 场景标签

 · 领域:桌面工具/效率

## 证据(README 行号)

> L27: LucidDesk 是一款免费、开源的原生 Windows 桌面整理工具。你可以用面板和自动分类规则收纳桌面图标，把常用文件夹直接摆在桌面上浏览，随时搜索并预览文件；也可以配合命令行或外部 AI Agent 安全地打理桌面布局。
> L73: |Agent 与命令行|支持通过内置 CLI 让外部 AI Agent 查看布局、预览整理方案并安全执行，或用脚本自动管理面板与备份|
> L112: - **开箱即用**：内置命令行工具和结构化 JSON 输出，无需在 LucidDesk 中配置大模型或 API 密钥。

## 星数曲线

```mermaid
xychart-beta
    title "Yuch3nE/luciddesk 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 22 --> 34
    line [23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]
```

2026-11-28 23 → 2026-12-27 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b10ea1359f04` · [字段定义](../../DATASET.md)*
