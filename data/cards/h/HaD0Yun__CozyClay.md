# HaD0Yun/CozyClay

⭐ 1,904 · JavaScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护 · 中文 README

**浏览器中的 3D 预演工具：先排戏再交给 AI 视频模型**

在浏览器中运行的实时三维预演（previs）软件：用几何体搭建场景、摆放布光、用方块角色走位，在时间线上布置镜头与剪切，绘制轨道摄影机并设定跟随对象。导出首尾帧关键帧包、灰盒参考片段、提示词、mp4、深度/法线通道与 OTIO 剪辑清单，供 AI 视频模型生成。Agent 面板支持自然语言描述动作（由运动书写模型产出运动规格，确定性引擎生成每帧并测量脚滑、接触、平衡），也可通过 MCP 服务器或终端 JSON 协议由外部 agent 驱动。需 Node.js 22.19+ 与 Chromium，无需 GPU、Python 或模型下载，运动生成需模型登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 场景/走位/镜头/剪切编排，导出帧+参考片段+提示词给视频模型
- Agent 面板、MCP 服务器、终端 JSON 三种 AI 驱动入口
- 运动书写模型+确定性引擎生成逐帧动作并测量脚滑/接触/平衡
- 提供 `npx cozyclay` 一条命令安装与运行

## 适用场景

- 为 AI 视频生成预先确定走位、机位与剪辑点，减少反复重跑
- 短片/动画前期用浏览器快速做镜头预演
- 通过 MCP 客户端用 agent 自动搭建和驱动场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L15:  Open source previs in a browser tab: block the set, move the cast, cut the camera, hand the shot to an AI video mo
> L87: |**Agent panel**|`Cmd/Ctrl+B` in the studio|Chat in the studio. Sign in with ChatGPT or use your own key (Anthropic
> L88: |**MCP server**|`npx -y cozyclay mcp`|Claude Desktop, Claude Code, Cursor or any MCP client.|

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1522 --> 2154
    line [1574, 1716, 1721, 1749, 1766, 1822, 1844, 1848, 1951, 2016, 2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904]
```

2026-11-08 1,574 → 2026-11-29 1,904（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a63e66d4d161` · [字段定义](../../DATASET.md)*
