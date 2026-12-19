# mifsopo1/MifBlender

⭐ 380 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 客户端操控运行中 Blender 的 MCP 服务器与插件**

由一个 MCP 服务器和一个 Blender 插件组成：向 Claude Code、Claude Desktop、Cursor 等 MCP 客户端暴露 759 个带类型检查的 bl_* 工具，覆盖建模、材质与 UV、绑定动画、模拟、渲染合成与网格质量检查。每次调用先校验再执行，执行后回读场景结果，一次调用对应一个撤销步骤。默认精简模式只加载 3 个工具按需查找其余，可配置加载全部。生成类 bl_gen_* 工具依赖用户自建的 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 759 个带类型检查的 Blender 工具，执行前校验、执行后回读场景
- 一次调用对应一个撤销步骤（Ctrl+Z 可回退）
- 精简模式按需加载工具，MIF_TOOL_PACKS 可配置 33 个工具包
- 所有通信仅限本机 127.0.0.1 并使用私有 token

## 适用场景

- 让 AI 助手在运行中的 Blender 里完成建模、材质与渲染任务
- 游戏开发中把高面数网格做减面并烘焙贴图
- 对渲染结果与参考图自动比对评分
- 导出适配 Unreal/Unity/Roblox 的资产

## 场景标签

 · 领域:3D 创作/AI 工具集成

## 证据(README 行号)

> L41: **MifBlender lets your AI assistant work inside a running Blender**, through 759 typed, checked tools. Free for any
> L128: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`
> L139: Modeling, materials and UVs, rigging and animation, simulation, rendering and compositing, and mesh quality checks

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 417
    line [3, 135, 288, 321, 332, 345, 358, 365, 369, 375, 380]
```

2026-11-20 3 → 2026-12-19 380（+377）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a7d0dead2386` · [字段定义](../../DATASET.md)*
