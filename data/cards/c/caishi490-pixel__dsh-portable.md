# caishi490-pixel/dsh-portable

⭐ 4 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/caishi490-pixel/dsh-portable) · 个人维护 · 中文 README

**把 DeepSeek Harness 便携化打包进 U 盘的 Windows 工具集**

针对 DeepSeek Harness (dsh) 命令行智能体框架的社区便携化包装工具集：通过 PowerShell 构建脚本把绿色 Node.js v24、纯 API Key 认证方式与本地 SQLite FTS5 全文索引一并打包进 U 盘或移动硬盘，插入任意 Windows 电脑即可运行，环境变量、缓存与工作区全部锁定在盘内。另附外置 NTFS 盘沙箱 ACL 修复脚本（含回滚）与便携 CLI 启动脚本，上游框架来自 DeepSeek AI（MIT License），本仓库同为 MIT。面向需要在多台 Windows 电脑间移动使用 dsh 且不留下本机痕迹的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PowerShell 一键构建便携包：自动下载 Node.js v24 并安装 @deepseek-ai/dsh
- 环境变量/缓存/工作区全部锁定盘内，零管理员权限、零 C 盘写入
- 内置 node:sqlite + FTS5 全文索引，含中文双字切分，零外部依赖
- 外置 NTFS 盘沙箱 ACL 修复脚本，带备份与 -Rollback 回滚

## 适用场景

- 在机房或他人电脑上临时使用 dsh，拔盘不留任何配置和记录
- 在多台 Windows 电脑间携带同一套 dsh 环境与索引
- 修复外置移动硬盘上运行时的沙箱 ACL 报错

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: > 你带 U 盘是把一整条会写代码、带记忆库、还会自己查资料的 **DeepSeek Harness (`dsh`)** 塞进移动硬盘到处串门。
> L34: - 把它从 C 盘老鱼缸连水（绿色 Node.js v24）、带鱼食（纯 API Key）、带水草（Skills + 本地 SQLite FTS5 全文索引）整体打包进 U 盘 / 移动硬盘 = **移动大肥鱼**。
> L109: - 本项目为社区便携化包装与踩坑工具集，上游核心智能体框架来自 DeepSeek AI / deepseek-harness（MIT License）。

## 星数曲线

```mermaid
xychart-beta
    title "caishi490-pixel/dsh-portable 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e506699666c2` · [字段定义](../../DATASET.md)*
