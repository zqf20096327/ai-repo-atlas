# ackness/covel

⭐ 97 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护 · 中文 README

**自托管 AI 角色扮演/RPG 工作室：AI 驱动互动故事与跑团**

Covel 是一个 MIT 许可的 AI RPG 工作室与模块化叙事引擎，支持视觉小说、互动小说与桌面跑团玩法。核心由 plugin/contract/step 三概念内核构成：外部规则插件运行在零网络 QuickJS WASM 沙箱中，每步提交将状态与剧情原子写入可分支的追加式故事树，支持撤销、重写、并排比较回复与分叉存档。叙事与状态结算可分配不同模型；提供 Desktop、Web、CLI 与 Docker 四种运行形态，内置四个世界与 36 个官方插件。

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

- 外部插件经 SHA-256 绑定后在零网络 QuickJS WASM 沙箱执行
- 原子 step 日志支持撤销、重写、回跳与分叉存档
- 叙事/判定/语音/转录/插图可分配不同模型，前缀稳定提示词缓存
- 内置英/简中/日/俄四种语言 UI，支持 Pack Studio 与 coding-agent 技能创作世界

## 适用场景

- 在浏览器或桌面端进行 AI 驱动的互动小说与跑团
- 自托管整套 RPG 引擎并接入本地或云端模型
- 用 TypeScript 插件编写自定义游戏规则与世界观
- 为 agent 编写世界包与插件并离线校验

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **An MIT-licensed AI RPG studio and modular storytelling engine—built as a next-generation tavern where gameplay run
> L15: Covel combines a tiny three-concept kernel (`plugin` · `contract` · `step`) with a full interactive studio for AI-d
> L71: - **Bring any model, self-host anywhere** — start immediately in offline demo mode, or connect OpenAI, Anthropic, G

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1307d96cc52f` · [字段定义](../../DATASET.md)*
