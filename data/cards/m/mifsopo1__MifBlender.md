# mifsopo1/MifBlender

⭐ 332 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手在运行中的 Blender 里建模渲染的 MCP 服务器与插件**

由 MCP 服务器与 Blender 插件两部分组成：向 Claude Code、Claude Desktop、Cursor 等 MCP 客户端暴露 737 个以 bl_ 开头的类型化工具，覆盖建模、材质与 UV、绑定动画、模拟、渲染合成与网格检查。机制上每次调用先做参数校验、执行后回读场景结果，一次调用对应一步 undo；默认 lean 模式按需加载工具包，可经环境变量加载全部 33 个工具包。支持 Blender 3.6–5.3，Windows 测试覆盖，macOS 为贡献者验证，Linux 未测试；生成式 bl_gen_* 工具需自建 ComfyUI。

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

- 737 个类型化工具覆盖建模/材质/绑定/动画/模拟/渲染
- 执行前参数校验、执行后回读场景，单次调用对应一步 undo
- 本地运行：插件仅监听 127.0.0.1，附带私有 token 认证
- 生成式 bl_gen_* 工具可接入自建 ComfyUI，其余工具基于显式参数

## 适用场景

- 用对话让 AI 在运行中的 Blender 里建模、调材质并渲染预览
- 游戏资产整理：高模减面并烘焙贴图（如 248,728 面降至 34,000 面）
- 通过 Claude Code 插件市场一键接入工具集
- 对渲染结果与参考图自动比对评分

## 场景标签

 · 领域:3D 创作/AI 工具链

## 证据(README 行号)

> L39: **MifBlender lets your AI assistant work inside a running Blender**, through 737 typed, checked tools. Free for any
> L111: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`
> L122: Modeling, materials and UVs, rigging and animation, simulation, rendering and compositing, and mesh quality checks

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 352
    line [3, 135, 288, 321]
```

2026-11-18 3 → 2026-12-12 321（+318）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `11bc3f45dcc4` · [字段定义](../../DATASET.md)*
