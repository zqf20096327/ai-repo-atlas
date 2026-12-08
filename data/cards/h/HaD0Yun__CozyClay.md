# HaD0Yun/CozyClay

⭐ 1,930 · JavaScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**浏览器端 3D 预演软件：AI agent 搭景，导出参考给视频模型**

在浏览器中运行的免费开源 previs 工具，按影视流程分四步：Stage（用方块搭建场景与角色，可让 agent 代建）、Move（用一句话生成动作并做脚部/手部约束检查）、Shoot（时间线上安排镜头、轨道与切换）、Export（导出参考视频、prompt、深度视频、mp4、OTIO 剪辑清单等）。场景可由三种入口的 AI agent 实时驱动：内嵌面板、MCP server、终端 CLI。需 Node.js 22.19+ 与 Chromium 浏览器，无需 GPU、Python 或模型下载；亦提供 macOS/Windows 安装包。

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

- 四步流程 Stage/Move/Shoot/Export，导出含参考视频、prompt、深度视频与 OTIO 剪辑清单
- 三种 agent 接入面：面板、MCP server（npx -y cozyclay mcp）、终端 JSON 协议
- agent 搭建场景的每一步修改均可撤销
- 导出的 AI video reference 隐藏方块人物、保留镜头与切换

## 适用场景

- 在调用付费 AI 视频模型前，先用 3D 方块确定走位、镜头与剪辑
- 通过 MCP 让 Claude Desktop/Cursor 等客户端实时搭建和修改预演场景
- 为视频模型生成含相机轨迹与镜头切换的参考视频与提示词
- 免费开源替代方案做影视预演（previz）

## 场景标签

 · 领域:影视预演/3D 动画工具

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L100: The same scene can be driven from three places, live in the viewport. Bring ChatGPT, Anthropic,
> L119: That is the whole install. You need Node.js 22.19 or newer and a Chromium browser. You do not need

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1522 --> 2154
    line [1574, 1716, 1721, 1749, 1766, 1822, 1844, 1848, 1951, 2016, 2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904, 1855, 1868, 1887, 1906, 1912, 1916, 1920, 1920]
```

2026-11-08 1,574 → 2026-12-08 1,920（+346）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6a3d0beea847` · [字段定义](../../DATASET.md)*
