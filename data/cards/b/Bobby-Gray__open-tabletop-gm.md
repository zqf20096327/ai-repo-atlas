# Bobby-Gray/open-tabletop-gm

⭐ 81 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Bobby-Gray/open-tabletop-gm) · [官网](https://neuralinitiative.ai) · 个人维护

**给桌面跑团玩家用的 LLM-agnostic 游戏主持人框架**

将跑团的机制部分交给本地 Python 工具链（骰子、先攻、HP、状态、日历、战役搜索），让 LLM 专注叙述与裁定。通过 OpenCode 运行，支持本地 LM Studio 模型或任意 OpenAI 兼容端点；战役状态以纯 Markdown 文件持久化。内置 D&D 5e 参考系统及 PF2e、BRP、Cities Without Number 兼容模块，可通过填写 system.md 模板接入其他 TTRPG。可选 Flask 显示伴侣在浏览器/电视上渲染会话面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md（GM 核心）+ system.md（游戏规则）双层插件架构
- 骰子、先攻、HP 等机制全部本地 Python 执行，零 LLM 参与
- 战役、NPC、角色表以纯 Markdown 文件持久化
- 带类型边的战役关系图，支持场景上下文查询

## 适用场景

- 用本地模型或 API 模型跑持续多会话的桌面跑团战役
- 为自制或小众 TTRPG 编写系统模块接入 GM 框架
- 在浏览器或电视上展示实时战斗与角色状态面板
- 导入预写 PDF/DOCX 模组生成结构化战役

## 场景标签

 · 领域:游戏/桌面角色扮演

## 证据(README 行号)

> L5: An LLM-agnostic Game Master framework for persistent tabletop RPG campaigns. Built to run on any model available thr
> L15: A GM framework that offloads everything mechanical to Python so the LLM can focus on narration and judgment:
> L17: - **Persistent campaigns** — state, world, NPCs, and character sheets survive across sessions in plain Markdown fil

## 星数曲线

```mermaid
xychart-beta
    title "Bobby-Gray/open-tabletop-gm 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 72 --> 82
    line [73, 74, 75, 76, 78, 79, 80, 81, 81]
```

2026-11-30 73 → 2026-12-29 81（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bdc031192357` · [字段定义](../../DATASET.md)*
