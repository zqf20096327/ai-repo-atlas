# basketikun/infinite-canvas

⭐ 11,609 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/basketikun/infinite-canvas) · [官网](https://canvas.best) · 个人维护 · 中文 README

**面向 AI 图片创作的开源无限画布工作台，集成生图、视频与助手**

以画布为核心界面把多画布项目、节点拖拽连线、AI 图片生成、参考图编辑、视频/音频生成、对话助手、提示词库与素材沉淀整合在同一工作台。提供 CLI 本地版（npx 一条命令启动）、纯 Web 版（docker compose 部署）与需自行构建的 Electron 桌面版三种形态。通过 OpenAI 兼容 Base URL + API Key 接入用户自配的模型渠道，支持自定义生图/视频接口调用方式；CLI 版通过 MCP 向 Codex、Claude Code 等外部 Agent 开放画布操作，内置插件市场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 本地版经 npx 一条命令启动，作品保存在本地 ~/.infinite-canvas/workspace
- 通过 OpenAI 兼容接口接入自配渠道，可自定义生图/视频接口调用方式
- MCP 画布工具向 Codex、Claude Code 等外部 Agent 开放画布操作
- 内置插件市场与最小插件模板，支持一键安装/更新插件

## 适用场景

- 在画布上拖拽节点编排文生图、参考图编辑与视频生成的创作流程
- 接入自己已有的 OpenAI 兼容中转 API 做图片迭代探索
- 让 Claude Code / Codex 等 AI 助手通过 MCP 操作本地画布

## 场景标签

`AI 助手` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L17: 无限画布是一款面向图片创作的开源工作台。它把画布编排、AI 图片生成、参考图编辑、对话助手、提示词库和素材沉淀放在同一个界面里，适合用来探索视觉方案并连续迭代图片结果。
> L101: - AI 创作：使用你配置的模型渠道，支持文生图、图生图、参考图编辑、文本问答、音频和视频生成。
> L128: npx -y @basketikun/infinite-canvas@latest serve --open

## 星数曲线

```mermaid
xychart-beta
    title "basketikun/infinite-canvas 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11294 --> 11637
    line [11322, 11345, 11361, 11391, 11416, 11442, 11463, 11482, 11506, 11558, 11583, 11609]
```

2026-12-20 11,322 → 2027-01-01 11,609（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d41f3f0fd854` · [字段定义](../../DATASET.md)*
