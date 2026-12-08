# Kentucky-ai/opentakeoff

⭐ 1,041 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Kentucky-ai/opentakeoff) · [官网](https://kentucky-ai.com) · 组织维护

**给建筑承包商的本地开源工程量计算、估价与投标工具**

在本地电脑运行的建筑招标图纸算量（takeoff）、估价与投标应用：测量墙、地坪、门、窗、电气等工程量，直接流转为估价单、投标表（XLSX/PDF）、提案与 RFI。AI 部分为可选功能：从 Kentucky AI 市场添加识图模型（墙/门/窗等，识别结果以建议形式待人工确认），Assistant 引用图纸行号作答；并提供 MCP 服务器，把 188 个工具开放给外部 AI agent。免费离线功能完整，市场模型按次付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别结果以建议形式呈现，需人工确认才计入，低置信度会询问
- MCP 服务器将 Assistant 的 188 个工具开放给 Claude Code、Cursor、ChatGPT 等 MCP 客户端
- 免费离线模式覆盖全部手动工具、估价投标流程与开源门检测器
- 支持英语、西班牙语、法语界面

## 适用场景

- 投标前从 PDF 图纸测量各专业工程量并生成报价
- 让 AI 识图模型自动布点后逐项人工审核保留
- 通过自己的 AI agent 以自然语言驱动算量工具
- 跟踪投标日期、往来投标邀请与中标记录

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L31: fixtures, on which sheet, at what scale. OpenTakeoff does that job, and the estimate that follows it, on your own
> L129: OpenTakeoff's MCP server connects **Claude Code, Codex, Cursor, Claude Desktop, ChatGPT** or any MCP client to the
> L162: **🔒 Yours, on your machine**

## 星数曲线

```mermaid
xychart-beta
    title "Kentucky-ai/opentakeoff 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 747 --> 1067
    line [773, 786, 791, 799, 806, 809, 823, 854, 859, 864, 869, 872, 877, 883, 905, 913, 924, 936, 946, 960, 979, 992, 1000, 1011, 1041, 1041]
```

2026-11-08 773 → 2026-12-08 1,041（+268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e4e161949a27` · [字段定义](../../DATASET.md)*
