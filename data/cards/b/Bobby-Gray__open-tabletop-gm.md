# Bobby-Gray/open-tabletop-gm

⭐ 75 · Python · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/Bobby-Gray/open-tabletop-gm) · [官网](https://neuralinitiative.ai) · 个人维护

**面向桌面RPG玩家的LLM无关跑团GM框架，本地持久化战役**

将跑团中机械部分全部交由 Python 本地处理的 GM 框架：骰子、先攻、HP/状态追踪、日历、战役检索零 LLM 参与，LLM 只负责叙述与裁决。战役状态、世界、NPC 与角色卡以纯 Markdown 文件跨会话持久保存，附带可选 Flask 展示伴生应用（浏览器/电视投屏）与类型边关系图。内置 D&D 5e、PF2e 兼容、BRP、Cities Without Number 兼容四个规则模块，通过 system.md 模板可移植其他 TTRPG。需先安装 OpenCode 并配置 LLM 提供方，支持 LM Studio、Ollama 等本地端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机制全部本地 Python 化：骰子、先攻、HP、定时效果、日历与战役检索
- 纯 Markdown 持久化战役与带源锚点的关系图
- 四个开箱规则模块，一个 system.md 即可移植任意 TTRPG
- 可选 Flask 展示伴生应用支持局域网投屏

## 适用场景

- 用本地小模型跑一场跨周持久的桌面 RPG 战役
- 把自己喜欢的 TTRPG 规则移植成系统模块来跑团
- 把当前战况实时投到客厅电视上供玩家查看
- 导入预先写好的 PDF/Markdown 模组开始结构化战役

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An LLM-agnostic Game Master framework for persistent tabletop RPG campaigns. Built to run on any model available thr
> L15: A GM framework that offloads everything mechanical to Python so the LLM can focus on narration and judgment:

## 星数曲线

```mermaid
xychart-beta
    title "Bobby-Gray/open-tabletop-gm 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 58 --> 76
    line [61, 62, 59, 65, 68, 70, 71, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-01 61 → 2026-12-04 75（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `f80e4069cc29` · [字段定义](../../DATASET.md)*
