# mifsopo1/MifBlender

⭐ 385 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手在运行中的 Blender 内建模/雕刻/动画的 MCP 服务器与插件**

MifBlender 由 Blender 插件与 MCP 服务器组成，向 AI 客户端提供 759 个带类型检查的工具，覆盖建模、材质与 UV、绑定动画、仿真、渲染合成与网格质量检查，支持 Blender 3.6–5.3。机制上每次调用先校验参数、执行后回读场景状态，一次调用对应一步撤销，渲染结果以图像返回并可用参考图打分；默认 lean 模式仅加载 3 个工具按需发现其余。Windows 经过测试，macOS 为贡献者测试，Linux 为社区测试。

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

- 759 个带类型检查的 MCP 工具，执行前校验、执行后回读场景
- 一次调用对应一步撤销，支持 --dry-run/--check/--uninstall 等 setup 选项
- lean 模式仅加载 find_tools/mif_call/run_python，33 个工具包按需加载
- 全部本地运行，仅监听 127.0.0.1 并以私有 token 鉴权

## 适用场景

- 用 Claude Code/Cursor 等客户端在 Blender 里做 AI 辅助建模与渲染
- 把游戏资产减面、烘焙贴图做成 game-ready
- 为 3D 打印或 gltf 导出准备模型

## 场景标签

 · 领域:3D/游戏开发工具

## 证据(README 行号)

> L41: **MifBlender lets your AI assistant work inside a running Blender**, through 759 typed, checked tools. Free for any
> L131: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 423
    line [3, 135, 288, 321, 332, 345, 358, 365, 369, 375, 380, 385]
```

2026-11-21 3 → 2026-12-20 385（+382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `22a405b793c7` · [字段定义](../../DATASET.md)*
