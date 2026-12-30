# KitionAI/kition

⭐ 987 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**人机同文件协作的 16 合 1 开源桌面编辑器套件**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 图纸与 3D 场景等 16 种编辑器（kit）整合进一个桌面应用，文件保存在本地文件夹。内置 AI agent 在相同编辑器中操作：每个 kit 声明可用命令，agent 执行与编辑器相同的命令修改文档，提供直接编辑或先起草再合并两种模式，操作步骤在面板可见。agent 模型可接入用户自选 provider 或使用官方托管服务；Claude Code、Codex、Cursor 等 MCP 客户端可经 CLI 使用同一批 kit。Apache-2.0，当前为 beta，Linux 版为实验性。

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

- 16 个专业编辑器覆盖办公、设计、媒体、工程，人机操作同一文件
- agent 通过开放协议 KHP 执行与编辑器相同的命令，可撤销或审核其修改
- 支持自带模型 provider，也可使用官方托管 AI（按月租用算力）
- MCP 客户端（Claude Code/Codex/Cursor）可不经 app 使用十六个 kit

## 适用场景

- 让 AI 修改已打开的 .psd 分层、.xlsx 公式或 .docx 样式并保留原格式
- 无账号本地编辑文档、表格、幻灯片等多种格式
- 把编辑器嵌入自己的产品或为自己的 agent 接入 kit

## 场景标签

 · 领域:办公/创意工具

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L36: Everything is open source: the app, the sixteen editors and the protocol the agent speaks.
> L155: Kition Desktop has an agent built in: connect your own model provider or use Kition's hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 704 --> 1012
    line [729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939, 949, 960, 966, 987]
```

2026-12-01 729 → 2026-12-30 987（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4cb95f6006e6` · [字段定义](../../DATASET.md)*
