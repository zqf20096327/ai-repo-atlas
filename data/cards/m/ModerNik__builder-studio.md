# ModerNik/builder-studio

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ModerNik/builder-studio) · [官网](https://builder-studio.modernik.dev) · 个人维护

**用代码与 AI 设计 Minecraft 建筑的 Windows 桌面工作站**

Electron 桌面应用，以 Python 构建脚本驱动 Minecraft 建筑设计：描述需求、3D 检查与手编辑、标注反馈、导出可粘贴的 .litematic/.schem 等格式。内置可选 AI 助手（Claude、Codex、Antigravity、本地 Ollama），编辑脚本并运行草稿；另经仅回环 MCP 服务器让外部代理查看与评审建筑。世界存档只读拷贝读取，建筑为纯文件加本地 Git 历史。提供 Windows 安装包，AGPL-3.0-only 许可，附带的 BS Engine 为独立许可的闭源编译发行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手编辑构建脚本、运行草稿并回显结果，可经 WinGet 安装检测到的 CLI
- Three.js 实时 3D 视口 + 手工编辑器（笔刷、印章、地形雕刻、撤销/重做）
- 仅回环 MCP 服务器（127.0.0.1:7341）供 Claude Code/Codex CLI/Claude Desktop 接入
- 一键导出 .litematic/.schem/.nbt/.schematic 并本地 Git 提交

## 适用场景

- 用自然语言让 AI 起草并迭代 Minecraft 建筑脚本
- 在 3D 视图中对照自己的世界地形预置建筑位置
- 给建筑做多方评审对比，导出原理图进游戏粘贴

## 场景标签

 · 领域:游戏工具/桌面设计工具

## 证据(README 行号)

> L7:  Builder Studio is a Windows desktop workstation for designing Minecraft builds with code and AI.
> L34: Work with **Claude** (Claude Code account), **Codex** (ChatGPT sign-in), **Antigravity** (Google sign-in), or a loc
> L85: |**Minecraft**|Minecraft Java Edition **1.12 – 26.3** (default `26.3`) for block textures, plus Litematica / WorldE

## 星数曲线

```mermaid
xychart-beta
    title "ModerNik/builder-studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4dbf6771d7b3` · [字段定义](../../DATASET.md)*
