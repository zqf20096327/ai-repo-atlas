# KitionAI/kition

⭐ 949 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/KitionAI/kition) · [官网](https://kition.ai) · 组织维护

**让用户与 AI 代理在相同文件上协作的 16 合 1 桌面编辑套件**

Kition Desktop 将文档、表格、幻灯片、PDF、分层图像、视频时间线、CAD 与 3D 场景等 16 种专业编辑器（kit）整合进一个桌面应用，文件保存在本地文件夹。内置 AI 代理通过 KHP 协议调用与编辑器相同的命令修改打开的文档，支持直接编辑或草稿审核两种模式；也可通过 npm CLI 让 Claude Code、Codex、Cursor 等 MCP 客户端无需本应用使用这些编辑器。桌面端支持 macOS、Windows，Linux 为实验性，当前为 beta 版，Apache-2.0 许可。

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

- 16 种编辑器覆盖办公、设计、媒体与工程，可读写 psd/xlsx/docx/dxf 等格式
- AI 代理与用户通过相同命令编辑同一文件，操作步骤在代理面板可见
- 提供 KHP 协议与 Kition SDK，供第三方代理或产品接入编辑器
- 内置代理可连接自有模型服务商或使用官方托管服务

## 适用场景

- 让 AI 代理直接修改我正在编辑的 psd 图层或 xlsx 公式
- 用 Claude Code 等 MCP 客户端在无界面环境下操作 16 种文件格式
- 本地离线编辑文档，无需注册账号

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Sixteen professional editors in one free desktop app, used by you and your AI agent on the same files.
> L147: The kits are full editors, not previews. Doc lays out pages with columns, drop caps and
> L156: Claude Code, Codex, Cursor and any other MCP client can use the same sixteen kits without the app:

## 星数曲线

```mermaid
xychart-beta
    title "KitionAI/kition 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 683 --> 973
    line [707, 713, 718, 729, 737, 750, 757, 764, 783, 796, 810, 824, 826, 828, 831, 835, 828, 883, 913, 932, 897, 905, 916, 929, 933, 939, 949]
```

2026-11-27 707 → 2026-12-26 949（+242）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4b441dac47ad` · [字段定义](../../DATASET.md)*
