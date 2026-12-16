# mifsopo1/MifBlender

⭐ 365 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手在运行中的 Blender 内进行 3D 建模的 MCP 服务器与插件**

由 MCP 服务器与 Blender 插件两部分组成：向 MCP 客户端暴露 741 个带类型检查的工具，覆盖建模、材质与 UV、绑定动画、模拟、渲染合成与网格质量检查。每个调用执行前校验参数、执行后读回场景状态，单次调用对应单步撤销；渲染结果以图像返回并可与参考图对比。提供 lean 默认工具包按需加载。本地运行、监听 127.0.0.1，插件为 MIT 许可，服务器免费含商用。已在 Windows 全量测试，macOS 与 Linux 为贡献者/社区测试。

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

- 741 个带类型检查的 Blender 工具，覆盖建模到渲染合成
- 执行前校验、执行后读回、单调用单撤销步的安全机制
- lean 模式默认只加载 3 个工具，按需或按 33 个工具包加载
- 本地运行：仅监听 127.0.0.1，自生成令牌，无独立网络调用

## 适用场景

- 用 Claude Code 或 Cursor 等客户端对话式操作 Blender 建模与渲染
- 把游戏资产的高面数网格减面并烘焙贴图，做成 game-ready
- 在 Blender 中通过自建 ComfyUI 调用生成式工具

## 场景标签

 · 领域:3D 创作/工具链

## 证据(README 行号)

> L40: **MifBlender lets your AI assistant work inside a running Blender**, through 741 typed, checked tools. Free for any
> L112: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 401
    line [3, 135, 288, 321, 332, 345, 358, 365]
```

2026-11-18 3 → 2026-12-16 365（+362）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `59a85db202f0` · [字段定义](../../DATASET.md)*
