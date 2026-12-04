# HaD0Yun/CozyClay

⭐ 1,906 · JavaScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**给视频创作者的浏览器 3D 预演工具，导出参考供 AI 视频模型**

浏览器中运行的开源 previs（预演）软件：通过 Agent 对话或手动搭建场景、摆放方块角色、编写动作与镜头轨道和剪辑点，再导出 AI 视频参考（参考视频+提示词）、深度视频、mp4 与 OTIO 剪辑清单。动作由 motion writer 规划、确定性引擎逐帧生成并检查脚底滑动、接触与平衡。安装仅需 Node.js 22.19+ 与 Chromium 浏览器，无需 GPU、Python 或模型下载；另提供 macOS/Windows 桌面包，支持 MCP server 与终端驱动三种 Agent 接入面。许可证为 AGPL-3.0-or-later。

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

- Stage/Move/Shoot/Export 四步流程：搭建场景、生成动作、布镜头、导出
- 三种 Agent 接入面：面板对话、MCP server（npx -y cozyclay mcp）、终端 JSON 协议
- 导出 AI 视频参考包：马赛克模糊参考视频+prompt.txt+场景数据
- 确定性动作引擎检查脚底滑动、接触与平衡，每步可撤销

## 适用场景

- 先用 3D 预演确定走位、镜头和剪辑点再交给 AI 视频模型生成
- 通过对话让 Agent 搭建场景并生成角色动作
- 为 Seedance 类视频模型提供一致的相机控制参考片段

## 场景标签

 · 领域:影视/动画创作工具

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L96: - **Cube figures in a toon look.** Characters are cube figures, drawn flat with black lines. The Studio opens on th
> L103: The same scene can be driven from three places, live in the viewport. Bring ChatGPT, Anthropic,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d3771366616f` · [字段定义](../../DATASET.md)*
