# mifsopo1/MifBlender

⭐ 415 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手在运行中的 Blender 里建模/动画/渲染的 MCP 服务器与插件**

提供 759 个带类型校验的工具，通过 MCP 协议接入运行中的 Blender（3.6–5.3），供 AI 客户端调用；每个调用先校验参数、执行后回读场景结果，一次调用对应一步撤销。工具覆盖建模、材质与 UV、绑定动画、模拟、渲染合成与网格质量检查；默认 lean 模式只加载 3 个工具按需发现其余。一切在本机运行，监听 127.0.0.1 并用 token 认证；生成类 bl_gen_* 工具需用户自备 ComfyUI。支持 uvx/pip 安装与手动装插件，Windows 经测试，macOS/Linux 由贡献者/社区测试。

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

- 759 个带类型校验与执行后回读的 Blender 工具
- 一次调用对应一步撤销，渲染/截图以图像返回
- lean 默认模式按需发现工具，33 个工具包可配置
- 本机运行：仅监听 127.0.0.1，token 认证，无自身网络调用

## 适用场景

- 用 Claude Code/Cursor 等 MCP 客户端对话式做 3D 建模与渲染
- 把游戏素材做减面/烘焙等 game-ready 处理
- 在 Blender 中批量执行材质、UV、绑定与动画操作

## 场景标签

 · 领域:3D 创作/AI 工具链

## 证据(README 行号)

> L41: **MifBlender lets your AI assistant work inside a running Blender**, through 759 typed, checked tools. Free for any
> L131: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 456
    line [3, 135, 288, 321, 332, 345, 358, 365, 369, 375, 380, 385, 387, 394, 396, 397, 404, 410, 415]
```

2026-11-28 3 → 2026-12-27 415（+412）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `42c0fb26991d` · [字段定义](../../DATASET.md)*
