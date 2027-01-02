# S4US/Roqer

⭐ 252 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/S4US/Roqer) · 个人维护

**Roblox Studio 开源 AI agent：用你的订阅构建、写脚本并试玩**

面向 Roblox Studio 的开源 AI agent（Electron 桌面应用）：用户下达需求后，agent 读取并编辑实例、属性与脚本，运行 solo 与多客户端试玩、读取输出、截图并做性能分析；可选 Blender 集成建模并上传，支持生成纹理与 UI 图标、R15 角色动画、Rojo 项目文件同步。模型侧复用用户已有的 ChatGPT（Codex）、Claude（Claude Code）、Gemini 订阅或任意 OpenAI/Anthropic 兼容端点；权限从只读到 Full auto 可调，脚本改动以 diff 展示。需 Windows 或 Linux+Vinegar，Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在用户自己的 place 内读写实例、属性与脚本，脚本变更后拒绝覆盖式编辑
- solo/多客户端试玩自检，读取服务端与客户端输出并截图
- 可选 Blender 建模、图像模型生成纹理与 UI 图标、R15 动画生成
- Studio 工具为独立 MCP server，可被 Claude Code、Cursor 等客户端复用

## 适用场景

- 用自然语言让 agent 在我的 Roblox place 里搭场景、写脚本并自动试玩
- 让 agent 生成武器特效、角色动画等游戏内容
- 把 Studio 工具接到我自己惯用的 MCP 客户端里使用

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open-source AI agent for Roblox Studio.
> L6:  Tell it what you want, and it builds, scripts, and playtests it in your place,
> L28: - **Your own model.** ChatGPT through the Codex app, Claude through Claude Code, Gemini through the Antigravity CLI

## 星数曲线

```mermaid
xychart-beta
    title "S4US/Roqer 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 224 --> 254
    line [226, 227, 228, 229, 231, 232, 234, 236, 238, 239, 240, 242, 241, 243, 245, 246, 251, 252, 252]
```

2026-12-03 226 → 2027-01-02 252（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b44eefdd5b29` · [字段定义](../../DATASET.md)*
