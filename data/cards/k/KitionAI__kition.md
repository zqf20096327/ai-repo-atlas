# KitionAI/kition

⭐ 828 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**内含 AI agent 的开源桌面套件，16 种专业编辑器共编辑同一批文件**

一个免费的桌面应用，将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 图纸和 3D 场景等 16 种编辑器（kit）集成在同一工作区，文件保存在本地文件夹。内置 AI agent 与用户在相同编辑器、相同文件上工作：每个 kit 向 agent 声明可运行命令，agent 以 Live 模式直接编辑或 Draft 模式先审后合并，操作可在 agent 面板查看。agent 可接入用户自选模型供应商或使用官方托管服务；Claude Code、Codex、Cursor 等 MCP 客户端也可不经本应用通过 CLI 使用这些 kit。macOS/Windows 提供下载，Linux 为实验性版本，当前为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个编辑器（kit）覆盖办公、设计、媒体与工程四类文件格式
- AI agent 与用户调用同一套编辑器命令，Live/Draft 两种编辑模式
- 通过开放的 Kit Harness Protocol（KHP）供任意 MCP 客户端接入
- 本地编辑无需账号，无使用分析收集与广告

## 适用场景

- 让 agent 帮我改 .psd 图层、.xlsx 公式或 .docx 条款
- 在同一个桌面应用里处理文档、表格、演示与设计文件
- 用 Claude Code/Cursor 等客户端通过命令行操作这些编辑器

## 场景标签

 · 领域:办公/创意/工程桌面套件

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L146: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 640 --> 852
    line [657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828]
```

2026-11-17 657 → 2026-12-16 828（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `aafc43731c10` · [字段定义](../../DATASET.md)*
