# lishehao/RPG_Demo

⭐ 54 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lishehao/RPG_Demo) · [官网](https://lishehao.github.io/RPG_Demo/) · 个人维护 · 中文 README

**基于 LLM 的交互式故事系统：一个前提生成 12 回合剧情**

前后端分离的交互式叙事应用：FastAPI 后端与 React 前端，将一个故事前提编译为 12 回合的剧情循环，每回合玩家选择选项或输入自由动作，系统在每次 LLM 调用前由 Python 代码组装回合状态（NPC 议程、压力、库存、近期后果），模型返回结构化输出并先持久化再渲染。支持会话保存、回放，以及 reviewer 视图逐回合查看状态。提供离线 fake 模式（无需 API key）；实时游玩需 OpenAI 兼容端点与密钥。作者声明这是作品集案例研究，非经验证的消费级产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 回合剧情循环，支持选项与自由文本动作
- Python 代码先组装回合状态，模型返回结构化输出后持久化
- reviewer 视图逐回合展示种子、角色、选项与结局状态
- APP_LLM_MODE=fake 离线模式无需 API key 即可运行 UI 与 API 流程

## 适用场景

- 在手机上玩一段短篇互动故事
- 作为状态管理与 LLM 结构化输出结合的应用案例参考
- 通过 reviewer 视图检查每一回合的生成依据

## 场景标签

 · 领域:游戏/互动叙事

## 证据(README 行号)

> L3: An interactive story system: one premise becomes a 12-turn story of choices or free actions, with saved sessions, re
> L35: The project asks one question: can an LLM story generator feel like a
> L41: consequence to pick the next move. The LLM writes the prose; the code around

## 星数曲线

```mermaid
xychart-beta
    title "lishehao/RPG_Demo 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 53 --> 61
    line [59, 60, 54, 54]
```

2026-11-25 59 → 2026-12-24 54（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6985e60e718b` · [字段定义](../../DATASET.md)*
