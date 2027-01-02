# iOfficeAI/OfficeCLI

⭐ 34,417 · C# · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/iOfficeAI/OfficeCLI) · [官网](https://officecli.ai) · 组织维护 · 中文 README

**面向 AI agent 的 Office 文件读写与自动化命令行工具**

单一二进制的命令行工具，供 AI agent 与开发者读取、编辑、生成 Word/Excel/PowerPoint 文件，无需安装 Office。文档元素以路径寻址，通过 add/set/get/remove 四个动词操作，支持 batch 脚本与 dump 还原为指令。内置 HTML 渲染引擎，可将文档渲染为 HTML 或逐页 PNG，供多模态 agent 执行渲染-检查-修正循环，watch 模式提供本地 HTTP 实时预览。安装时自动将 officecli skill 写入检测到的 AI 编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.2 天,年发版 100,20 位贡献者
- 涨星:近 1 天 **+45**(自 20261016 起算)
- 安装:npm 包 `@officecli/officecli` 月下载 57,015
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 单二进制自包含，内嵌 .NET 运行时，无需安装 Office
- 内置 HTML 渲染引擎，输出 HTML/PNG 供多模态 agent 查看渲染结果
- docx/xlsx/pptx 三种格式均支持读取、修改、创建
- 安装时自动向 Claude Code/Cursor/Windsurf/GitHub Copilot 等注入 skill

## 适用场景

- 让 AI agent 根据提示生成演示文稿或报告
- 从数据库或 API 数据自动生成文档并在 CI/CD 中运行
- 批量处理文档（查找替换、样式更新）
- 无显示器的 Docker/服务器环境中做无头 Office 自动化

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: > **OfficeCLI is the world's first and the best Office suite designed for AI agents.**
> L70: This copies the binary to your PATH and installs the **officecli skill** into every AI coding agent it detects — Cl

## 星数曲线

```mermaid
xychart-beta
    title "iOfficeAI/OfficeCLI 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33693 --> 34482
    line [33758, 33772, 33783, 33795, 33831, 33881, 33941, 33971, 33999, 34027, 34056, 34067, 34117, 34147, 34159, 34181, 34196, 34217, 34268, 34307, 34334, 34344, 34358, 34380, 34397, 34417, 34417]
```

2026-12-04 33,758 → 2027-01-02 34,417（+659）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `cc6bb2b3cf72` · [字段定义](../../DATASET.md)*
