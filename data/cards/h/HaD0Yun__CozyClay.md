# HaD0Yun/CozyClay

⭐ 1,906 · JavaScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**给影视创作者做浏览器 3D 预演并导出 AI 视频参考**

浏览器内运行的免费开源 previs 工具：用方块搭建场景、摆放立方体角色、编排运镜与剪辑，最终导出参考视频、prompt、深度视频等文件交给 AI 视频模型生成成片。AI 部分体现为对话式 agent（Agent 面板、MCP server、终端三种入口）搭建场景并生成动作，动作由确定性引擎逐帧计算并检查脚底滑动、接触与平衡。安装只需 Node 22.19+ 与 Chromium，无需 GPU、Python 或模型下载；许可为 AGPL-3.0-or-later，贡献者需签 CLA。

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

- 三入口 agent 控制：Agent 面板（Cmd/Ctrl+B）、MCP server、终端 cclay live
- 导出 AI video reference（马赛克遮挡参考视频+prompt）、深度视频、mp4 与 OTIO 剪辑单
- 确定性动作引擎逐帧校验脚底滑动、接触与平衡，每步可撤销
- 支持 macOS/Windows 安装包与 npx/npm/源码多种安装途径

## 适用场景

- 在花钱调用视频模型前先用 3D 方块确定走位、机位与剪辑点
- 通过 Claude Desktop、Cursor 等 MCP 客户端用对话驱动场景搭建
- 为 AI 视频生成提供统一机位与剪辑的参考片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L96: - **Cube figures in a toon look.** Characters are cube figures, drawn flat with black lines. The Studio opens on th
> L122: That is the whole install. You need Node.js 22.19 or newer and a Chromium browser. You do not need

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1522 --> 2154
    line [1574, 1716, 1721, 1749, 1766, 1822, 1844, 1848, 1951, 2016, 2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904, 1855, 1868, 1887, 1906]
```

2026-11-08 1,574 → 2026-12-04 1,906（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b733d83e67c2` · [字段定义](../../DATASET.md)*
