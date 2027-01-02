# dvdobrovolskiy/AutoGAD

⭐ 11 · C# · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/dvdobrovolskiy/AutoGAD) · [官网](https://dobrovolskiy.com/ru/work/autogad?utm_source=github&utm_medium=referral&utm_campaign=autogad-mcp&utm_content=about) · 个人维护 · 中文 README

**AutoCAD 插件：让 AI agent 通过 MCP 检查并绘制 DWG 图纸**

以 AutoCAD 2025/2026 插件形式运行（C#/.NET），提供本地 MCP server 供外部 AI agent 连接，读取活动图纸的图层、块、实体等上下文，通过工具调用执行绘图、修改、文字、尺寸、表格导出等操作；写操作默认弹出确认对话框，可设 Auto-approve。内置停靠式聊天面板支持 Anthropic 与 OpenAI 兼容 API，支持图片/草图转矢量、Excel/CSV 表格导出、会话记忆与 token 费用统计。面向需要在 AutoCAD 中让 agent 代为绘图的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP server 检查活动 DWG 并执行绘图/修改工具
- 手绘草图按尺寸精确重绘；无尺寸图片本地矢量化（trace_image，无 token）
- 表格按需生成并导出 Excel/CSV 或 AutoCAD 表
- 每回合报告 token 用量与费用估算，支持缓存统计

## 适用场景

- 让 AI agent 依据文字描述或草图直接绘制 DWG 图纸
- 从图纸生成设备/材料清单导出到 Excel
- 对已有图纸做批量文字替换、图层与块管理
- 把照明/配电等设计要求交给 agent 起草后人工复核

## 场景标签

 · 领域:工程设计/CAD 工具

## 证据(README 行号)

> L4: 2. Use any ai agent, claude, codex, deepseek, whatever. Prompt - connect to autocad with autogad`s local mcp server
> L29: To get started, install AutoGAD, open AutoCAD 2025 or 2026, and enable **Settings → Local MCP server**. The docked 
> L37: - **See the drawing** — a compact snapshot (meta, units, extents, layers, layouts, entity counts,

## 星数曲线

```mermaid
xychart-beta
    title "dvdobrovolskiy/AutoGAD 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-30 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `619d46f3f54d` · [字段定义](../../DATASET.md)*
