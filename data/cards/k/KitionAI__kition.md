# KitionAI/kition

⭐ 828 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**人与 AI agent 共同编辑文件的 16 合 1 开源桌面编辑套件**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 种编辑器（kit）整合进一个桌面应用，文件保存在本地文件夹。内置 AI agent 通过 Kit Harness Protocol（KHP）调用与编辑器相同的命令来修改打开的文件，支持 Live（直接编辑、可撤销）与 Draft（先审阅后合并）两种模式；也可连接自有模型提供商或使用官方托管服务。macOS/Windows 提供下载，Linux 为实验性版本，当前处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 种 kit 编辑器覆盖办公、设计、媒体与工程场景
- agent 与用户通过同一命令集编辑同一文档，操作步骤可在面板查看
- 开放协议 KHP，任何 agent 或 MCP 客户端（Claude Code、Codex、Cursor）可不经应用直接使用 kit
- 本地编辑无需账号，无使用数据收集与广告

## 适用场景

- 让 AI agent 修改我打开中的 .psd 图层或 .xlsx 公式
- 在同一个桌面应用里完成文档、表格、幻灯片和 CAD 图纸的编辑
- 通过 MCP 客户端把 16 种编辑器接入已有的 agent 工作流
- 用 Kition SDK 把编辑器嵌入自己的网页产品

## 场景标签

 · 领域:办公/创意编辑软件

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L146: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.
> L158: - **Open source.** Kition Desktop, the sixteen kits and the Kition SDK are Apache-2.0.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 627 --> 844
    line [645, 647, 651, 657, 666, 674, 675, 677, 681, 686, 691, 701, 707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826]
```

2026-11-13 645 → 2026-12-12 826（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0270e44cd9a1` · [字段定义](../../DATASET.md)*
