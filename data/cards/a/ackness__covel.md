# ackness/covel

⭐ 97 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护 · 中文 README

**自托管的 AI 角色扮演/RAG 游戏工作室：插件化叙事引擎**

MIT 许可的 AI RPG 工作室与模块化叙事引擎，面向想玩/自建互动故事、视觉小说与桌上冒险的用户。核心为 plugin/contract/step 三概念内核：外部规则插件在零网络 QuickJS WASM 沙箱中运行，每步将状态与剧情原子提交到追加式故事树，支持撤销、重写、分叉存档。提供 macOS/Windows 桌面包、浏览器 Demo、无前端 CLI 与 Docker 四种形态，内置英/简中/日/俄四语界面，模型由用户自带 API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 外部插件以 SHA-256 绑定并在零网络 QuickJS WASM 沙箱执行
- 每步原子提交状态与剧情，支持撤销/重写/对比/分叉
- 可按旁白、判定、语音、转录、插画分别指定不同模型并路由
- 36 个官方插件、8 种玩法预设、5 种旁白模式

## 适用场景

- 在浏览器或桌面玩 AI 驱动的互动小说与跑团冒险
- 自托管整套服务并用本地模型跑团
- 用 Pack Studio 或编码 agent 制作自己的世界与插件

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L15: Covel combines a tiny three-concept kernel (`plugin` · `contract` · `step`) with a full interactive studio for AI-d
> L71: - **Bring any model, self-host anywhere** — start immediately in offline demo mode, or connect OpenAI, Anthropic, G
> L67: - **Composable gameplay, not one fixed genre** — 36 official plugins, 8 gameplay presets (*Story*, *Tabletop RPG*, 

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 82 --> 98
    line [83, 84, 85, 87, 90, 91, 93, 94, 95, 97, 97]
```

2026-12-02 83 → 2027-01-01 97（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a110c2ebad39` · [字段定义](../../DATASET.md)*
