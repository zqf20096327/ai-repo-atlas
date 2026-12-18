# Kentucky-ai/opentakeoff

⭐ 1,177 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Kentucky-ai/opentakeoff) · [官网](https://kentucky-ai.com) · 组织维护

**给建筑投标团队的开源图纸算量与估价桌面软件**

本地运行的施工算量（takeoff）、估价与投标应用：对图纸做测量、计数与条件标注，结果直接流入估算、投标书与报价单，全程同一应用内完成。AI 部分包括从 Kentucky AI 市场添加读取图纸的模型（墙体、门、窗识别，识别结果作为建议需人工确认才计入）、带引用出处的 Assistant，以及 MCP 服务器把 188 个工具开放给外部 AI agent。本地功能免费，市场模型按次付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测量→估算→投标书/报价单在同一应用内流转，无需重新录入
- MCP 服务器连接 Claude Code、Cursor、ChatGPT 等 MCP 客户端，复用全部 Assistant 工具
- 模型识别结果以建议形式呈现，保留前不计入，低置信度发现会询问用户
- 支持导入价格表、人工费率、供应商报价（含 PDF），自动处理增补与 RFI

## 适用场景

- 投标前对电气、地板、暖通、框架等分项做图纸算量
- 把测量数量直接转成估价与投标文件
- 用自有 AI agent 通过 MCP 在图纸上执行算量任务
- 管理投标日期、中标签记录与招标邮件导入

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L30: A **takeoff** is the measuring every construction bid starts with: how much wall, how much floor, how many doors an
> L129: OpenTakeoff's MCP server connects **Claude Code, Codex, Cursor, Claude Desktop, ChatGPT** or any MCP client to the
> L186: |**AI models**|The Assistant and automatic takeoffs, on the language model you choose (Claude, GPT, Gemini, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "Kentucky-ai/opentakeoff 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 833 --> 1208
    line [864, 869, 872, 877, 883, 905, 913, 924, 936, 946, 960, 979, 992, 1000, 1011, 1041, 1066, 1096, 1112, 1127, 1137, 1147, 1163, 1171, 1177]
```

2026-11-19 864 → 2026-12-18 1,177（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `aeba0b12c5b2` · [字段定义](../../DATASET.md)*
