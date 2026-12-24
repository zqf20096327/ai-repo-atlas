# DinyDiny/dsh-excalidraw

⭐ 4 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/DinyDiny/dsh-excalidraw) · 个人维护 · 中文 README

**DSH 侧边栏的 Excalidraw 编辑器插件：画布即文件供智能体读取**

DSH 的插件，在右侧边栏挂载真正的 Excalidraw 编辑器（@excalidraw/excalidraw），画布场景以普通 JSON 文件存于工作区 .dsh/excalidraw 目录，支持 diff、提交与外部编辑；写入原子化并带单调修订号，画布约一秒内感知外部变更。向智能体提供五个工具：导入、从 Excalidraw+ 刷新、打开、导出 SVG、读取当前场景。另有不加载编辑器的只读 SVG 视图。要求 DSH 0.2.1-rc.1 以上与 Node.js ≥ 22.19；Excalidraw+ 仅刷新功能需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景文件为普通 Excalidraw JSON，可 diff/提交/外部打开
- 双向实时：编辑自动保存，外部写入约一秒反映到画布
- 五个智能体工具（导入/刷新/打开/导出/读取当前场景）
- 自托管字体、双语界面与画布背景预设

## 适用场景

- 在 DSH 对话中直接询问当前图表里的服务与连接关系
- 让智能体按描述修改图表并与手绘编辑共用同一文件
- 把已有 .excalidraw 场景导入工作区并导出 SVG

## 场景标签

 · 领域:开发者工具/图表

## 证据(README 行号)

> L12:  A real Excalidraw editor in DSH's right sidebar. Every scene is a file in your workspace, so the agent reads exact
> L41: - **Five agent tools**: import, refresh from Excalidraw+, open, export, and read the scene the tab is showing.
> L91: - **DSH** `>= 0.2.1-rc.1 < 0.3.0`. The editor tab uses DSH's right sidebar; the SVG view works on a stock DSH.

## 星数曲线

```mermaid
xychart-beta
    title "DinyDiny/dsh-excalidraw 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 5, 4, 4]
```

2026-12-13 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3d87314713b1` · [字段定义](../../DATASET.md)*
