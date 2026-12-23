# lovetimo0421/yumina-oss

⭐ 58 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/lovetimo0421/yumina-oss) · 个人维护

**AI 原生互动小说引擎：让模型驱动剧情、状态与视听**

开源互动小说引擎，创作者可用 AI 直接驱动叙事玩法，并集成到游戏、书籍、视觉小说、电影等媒介。仓库包含引擎库（跑卡片的世界书/提示词/状态/行为）、本地服务器与应用（编辑器+播放器）及面向 AI 编码工具编写的 world-spec 卡片规范。一轮交互中服务端组装提示词、流式获取模型回复、解析指令并应用到状态管理器。本地版用自己的模型 key，无登录；数据存嵌入式 PostgreSQL。运行需 Node.js 22+ 与 pnpm，动图封面上传另需 Python+Pillow 与 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只输出指令不执行代码，引擎据结构化数据应用效果
- world 文件可声明状态变量、规则触发器、回合制战斗与多智能体社交模拟
- 支持导入社区 V2/V3 角色卡与世界书，导出为内嵌 JSON 的 PNG 卡片
- 提供 `POST /api/ai/v1/turns` API，游戏可调用本地服务器跑卡片

## 适用场景

- 在编辑器里写角色与世界书并直接游玩导出
- 把引擎打包进自己的游戏，用玩家的 key 调用模型
- 自托管服务器，用自己的 key 和数据跑完整应用

## 场景标签

 · 领域:游戏/互动叙事

## 证据(README 行号)

> L3: An open-source engine for AI-native interactive fiction. Yumina is a toolset that allows creators to use AI as a gam
> L74: Keys are added in the app, not in config files. Supported: OpenRouter, Anthropic, OpenAI, Google, Ollama (local, de

## 星数曲线

```mermaid
xychart-beta
    title "lovetimo0421/yumina-oss 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 62
    line [16, 17, 19, 38, 39, 54, 55, 56, 57, 56, 57, 58, 57, 58, 58]
```

2026-11-24 16 → 2026-12-23 58（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c2960ae00022` · [字段定义](../../DATASET.md)*
