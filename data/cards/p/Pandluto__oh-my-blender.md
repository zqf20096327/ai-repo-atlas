# Pandluto/oh-my-blender

⭐ 52 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Pandluto/oh-my-blender) · 个人维护 · 中文 README

**Agent 驱动的 Blender 2D/3D 动效框架，可编辑输出**

面向 Blender 的 agent 驱动 2D/3D 动效框架，统一 blender2dkits Python 核心、CLI、MCP 服务器与可选插件包。工作流为用 Python 设计镜头、在无头 Blender 中渲染帧，并交付可编辑的 .blend 文件给设计师。提供 244 条 After Effects/Resolve/Fusion 特效名称翻译表、Remotion/Three.js 映射、glTF 场景层，以及带复核门禁与升级机制的参考镜头复刻流程。需 Blender 5.3、Python 3.13+、Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI 与 MCP 服务器，可经 Codex/Claude Code 插件市场安装
- 244 条特效翻译表：195 条 kit 调用、30 条 Blender 原生机制、19 条自定义代码
- 支持 glTF 场景导入、GLSL 着色器转换与 17 种混合模式的 2D 层叠栈
- 内置 review 门禁与两遍盲评机制控制交付质量

## 适用场景

- 用 agent 在 Blender 中批量设计与渲染动效镜头
- 将 Remotion/After Effects 特效按名称翻译为 kit 调用
- 把可编辑的 .blend 交给设计师继续加工

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L23: > **Oh My Blender** is an agent-driven 2D & 3D motion framework for Blender, unifying the verified `blender2dkits` 
> L27: Use Oh My Blender from any project. Install Git, Node.js 18+ and Python 3.13+, then run **one** of the following bl
> L91: The table covers **244** After Effects, Resolve and Fusion entries. Of these, **195** use kit calls, **30** describ

## 星数曲线

```mermaid
xychart-beta
    title "Pandluto/oh-my-blender 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 52
    line [30, 34, 37, 38, 39, 40, 43, 45, 50, 50]
```

2026-12-18 30 → 2027-01-02 50（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e4bb495c85a` · [字段定义](../../DATASET.md)*
