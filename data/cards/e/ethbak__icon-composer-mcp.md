# ethbak/icon-composer-mcp

⭐ 86 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ethbak/icon-composer-mcp) · [官网](https://www.npmjs.com/package/icon-composer-mcp) · 个人维护

**面向 AI agent 的图标 CLI/MCP server：程序化生成 .icon 包**

一个 CLI 与 MCP server，用于从 PNG/SVG 字形程序化创建和编辑 Apple .icon 包并配置 Liquid Glass 效果（iOS 26+），支持暗色/着色外观、多图层、背景填充等。工作流基于 Apple 的 Icon Composer 与 ictool 完成渲染（需 macOS + Icon Composer.app），但平面预览、包创建/编辑、营销导出可在任意平台运行。提供 12 个 MCP 工具与 3 个工作流提示词，供 Claude Code、Claude Desktop、Cursor、Windsurf、VS Code 等 MCP 客户端接入，也可独立作 CLI 使用（npm 全局安装，Node.js 18+）。与 Apple 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 MCP 工具 + 3 个带内置指令的工作流提示词，供 agent 调用
- 完整 Liquid Glass 参数配置：高光、模糊材质、阴影、半透明、混合模式
- 支持 .png/.jpg/.svg/.webp/.heic 等输入格式
- App Store Connect 营销图标导出（无 alpha，规避 ITMS-90717）

## 适用场景

- 让 AI agent 通过 MCP 工具为我生成和调整 iOS/macOS 应用图标
- 在 CI 中程序化批量创建 .icon 包并导出多尺寸预览
- 为 App Store Connect 导出符合规范的 1024x1024 营销图标

## 场景标签

 · 领域:开发者工具/图标与资源生成

## 证据(README 行号)

> L5:  CLI and MCP server for creating images, icons, and logos with Liquid Glass effects (iOS 26+). Not affiliated with A
> L22: - **AI-agent ready**: 12 MCP tools + 3 workflow prompts with built-in instructions
> L100: The server uses stdio transport. Most MCP clients use this config format:

## 星数曲线

```mermaid
xychart-beta
    title "ethbak/icon-composer-mcp 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 73 --> 87
    line [74, 75, 76, 77, 78, 80, 82, 83, 84, 85, 86]
```

2026-11-27 74 → 2026-12-26 86（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ad3b03ad5810` · [字段定义](../../DATASET.md)*
