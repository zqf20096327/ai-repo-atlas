# gavinyork/zephyr3d

⭐ 144 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/gavinyork/zephyr3d) · [官网](https://zephyr3d.org) · 组织维护 · 中文 README

**给浏览器开发者提供跨 WebGPU/WebGL2 的 TypeScript 3D 渲染引擎**

面向浏览器的 TypeScript 实时渲染引擎，同一代码库以 WebGPU 为完整后端、WebGL2 为回退，从单份 TypeScript 着色器描述生成 WGSL 与 GLSL。功能覆盖角色渲染（皮肤/头发/VRM）、开放世界（clipmap 地形、FFT 海洋、体积云）、DDGI 全局光照、多样后处理，并附场景图、动画、Rapier 物理与模块化 npm 包。提供基于该引擎的浏览器版与 Electron 桌面版可视化编辑器，支持节点图材质、地形雕刻与插件 API。README 明确不提供 gameplay 框架与网络，1.0 前 API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单份 TypeScript 着色器源生成 WGSL 与 WebGL2 GLSL 两种输出
- 包含角色皮肤/头发着色、clipmap 地形、FFT 海洋与 DDGI 全局光照
- 可视化编辑器覆盖场景编辑、节点图材质、地形雕刻与插件 API
- Electron 桌面版内嵌 MCP server，允许 AI agent 与外部工具驱动编辑器

## 适用场景

- 在浏览器中开发需要角色或开放世界渲染的 Web 项目
- 构建自定义工具或内部编辑器并需要可读源码的引擎
- 学习 Web 渲染或研究完整引擎的组织方式

## 场景标签

 · 领域:游戏引擎/图形渲染

## 证据(README 行号)

> L3: Characters and open worlds, rendered in the browser with WebGPU.
> L4: A TypeScript engine with a visual editor, falling back to WebGL2.
> L156: MCP server that lets AI agents and external tools drive the editor, and a built-in LLM assistant.

## 星数曲线

```mermaid
xychart-beta
    title "gavinyork/zephyr3d 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-05"]
    y-axis "stars" 138 --> 145
    line [141, 139, 143, 144, 144]
```

2026-11-02 141 → 2026-12-05 144（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `aa3545613bfe` · [字段定义](../../DATASET.md)*
