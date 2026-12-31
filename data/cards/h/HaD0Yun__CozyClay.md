# HaD0Yun/CozyClay

⭐ 1,844 · JavaScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护

**给编码 Agent 用的 3D 场景编辑器，内置 MCP 服务器**

基于 Three.js 的浏览器 3D 编辑器，内置 MCP 服务器：编码 Agent（Claude Code、Codex 或任意 MCP 客户端）按描述生成单个 Three.js 场景文件，保存后实时呈现在编辑器中；用户可手动移动物体、摆姿态、绘制相机路径与剪辑分镜，手动改动会保留在文件旁并在 Agent 下次重写时存活；最终将时间线导出为视频/深度/模糊马赛克（mp4），可作为视频模型（如 Seedance）的参考输入。仓库为开源 3D Studio，CozyClay Desktop（Mac 应用）为另一独立产品，不在此仓库开发。附带 1,000 项任务对 Blender 的基准测试数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，Agent 每次保存文件即在编辑器中实时显示
- 手动调整（摆位、相机路径、分镜）与 Agent 代码重写可并存
- 时间线导出 mp4 视频/深度/模糊马赛克，供视频模型作参考
- 提供 1,000 项任务与 Blender 官方 MCP、plain three.js 的基准对比数据

## 适用场景

- 让 Claude Code 或 Codex 用自然语言生成 3D 场景并在浏览器中查看
- 做 AI 视频前期预演（previs）：灰盒布局后交给视频模型生成
- 手动调相机与分镜，配合 Agent 迭代场景代码

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L16:  A Three.js editor with a built-in MCP server.
> L35: > **This repository is the open source 3D Studio** (block, pose, camera and cuts in the browser).
> L41: 1. **Tell your agent the scene.** Claude Code, Codex or any MCP client writes it as one Three.js file. Every save a

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1722 --> 1969
    line [1868, 1887, 1906, 1912, 1916, 1920, 1930, 1940, 1949, 1811, 1821, 1834, 1873, 1893, 1742, 1758, 1770, 1779, 1765, 1774, 1795, 1763, 1773, 1782, 1789, 1822, 1844]
```

2026-12-02 1,868 → 2026-12-31 1,844（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ef8f60aad565` · [字段定义](../../DATASET.md)*
