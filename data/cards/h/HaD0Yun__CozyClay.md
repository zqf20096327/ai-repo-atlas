# HaD0Yun/CozyClay

⭐ 1,795 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**给影视预演作者的浏览器 3D 分镜工具，导出参考供 AI 视频模型使用**

浏览器中运行的开源 3D 预演（previs）工作室：按 Stage/Move/Shoot/Export 流程搭建场景、给方块角色编排动作、铺设相机轨道与剪辑时间线，再导出 AI 视频参考视频、深度视频与 mp4。AI 部分以 Agent 面板、MCP 服务器与终端三种方式驱动场景编辑，需 Node.js 22.19+ 与 Chromium 浏览器，无需 GPU 或模型下载；仓库不含 CozyClay Desktop Mac 应用。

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

- 浏览器内 3D 分镜：场景搭建、角色动作、相机轨道与剪辑时间线
- 导出 AI 视频参考（参考视频+prompt）、深度视频与 mp4
- Agent 面板 / MCP 服务器（npx -y cozyclay mcp）/ 终端三种方式驱动场景
- macOS 与 Windows 安装包可下载

## 适用场景

- 在生成 AI 视频前先用 3D 分镜确定走位、镜头与剪辑
- 通过对话让 agent 搭建场景并编排角色动作
- 为视频模型提供相机与剪辑一致的参考片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L24: > **This repository is the open source 3D Studio** (block, pose, camera and cuts in the browser).
> L68:  Build the place and the cast. Tell the agent what is there, or put the blocks down yourself: buildings, props, lig
> L104: The same scene can be driven from three places, live in the viewport. Bring ChatGPT, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1706 --> 2138
    line [2102, 2037, 2070, 2074, 1904, 1855, 1868, 1887, 1906, 1912, 1916, 1920, 1930, 1940, 1949, 1811, 1821, 1834, 1873, 1893, 1742, 1758, 1770, 1779, 1765, 1774, 1795]
```

2026-11-25 2,102 → 2026-12-24 1,795（-307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e61b791a1673` · [字段定义](../../DATASET.md)*
