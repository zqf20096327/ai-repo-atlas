# EdwardAThomson/DungeonGPT-JS

⭐ 14 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/EdwardAThomson/DungeonGPT-JS) · [官网](https://dungeongpt.xyz/) · 个人维护

**让 LLM 担任地下城主的网页文字冒险 RPG**

基于 React 的网页角色扮演游戏：表单式角色创建、角色管理、队伍组建，进入由 AI 担任地下城主的互动文字冒险。游戏机制在代码中确定性判定（d20 掷骰、任务里程碑由引擎裁定），AI 仅负责叙事与总结。包含程序化生成的世界地图、城镇、可探索地点、商店经济、装备系统与战役接续；通过设备端嵌入历史检索（RAG）实现剧情记忆。生产环境部署于 Cloudflare Pages/Workers；本地开发需配置 LLM API key，Node 后端负责角色存取持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 地下城主叙事，d20 掷骰与任务判定由引擎确定性执行
- 设备端嵌入式历史检索（RAG）实现剧情记忆
- 程序化生成世界地图、城镇、副本与商店经济
- 四档会员等级，会员可通过 OpenRouter 使用高级模型池

## 适用场景

- 在浏览器中与 AI 地下城主进行文字冒险游戏
- 创建详细角色并与队伍一起跑多章节战役
- 本地部署时接入自己的 OpenAI/Gemini/Claude API key

## 场景标签

 · 领域:游戏/AI 叙事

## 证据(README 行号)

> L5: This is a web application built with React that allows users to create detailed characters for role-playing games, m
> L23: * **AI-Powered Game:** Engage in an interactive text-based adventure where the AI acts as the game master, respondi
> L38: * **AI Models:** Runs on Cloudflare Workers AI with a curated 4-model lineup (GPT-OSS 120B/20B, Llama 4 Scout, Llam

## 星数曲线

```mermaid
xychart-beta
    title "EdwardAThomson/DungeonGPT-JS 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5631a82aea6f` · [字段定义](../../DATASET.md)*
