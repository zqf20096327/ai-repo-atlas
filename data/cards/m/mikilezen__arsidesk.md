# mikilezen/arsidesk

⭐ 18 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mikilezen/arsidesk) · [官网](https://mikilezen.github.io/arsidesk-web/) · 个人维护

**自然语言驱动的 Windows 桌面自动化 AI agent，人人可用**

开源的 Windows 桌面自动化 agent：用户以自然语言下达任务，agent 打开应用、点击、输入，覆盖 Word/Excel/PowerPoint 与文件管理。安全机制为分级执行：AI 只提议动作，小型 ML 分类器标注动作类型与风险分，独立策略引擎做最终放行决策；替换/删除默认关闭，发送文件必须逐次审批。Electron 桌面应用 + Python agent，需 Windows 11，用户自配 API key 选择 OpenAI 或 Gemini 模型。处于 Public Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 提议动作，独立策略引擎决策执行，人类审批介入
- ML 分类器为每个动作（读/建/改/移/删）标注风险分
- 记录每步操作、审批与结果的 Trace，可回放此前成功轨迹
- 屏幕方式控制 Windows 应用（Office、文件管理器）

## 适用场景

- 用一句话生成排版好的 Word 报告或修整 PPT
- 自动整理文件夹并按类型归档文件
- 需要人工审批的文件外发场景
- 通过可回放轨迹固化重复性桌面流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: ArsiDesk completes tasks on your Windows computer from a plain-language instruction. It opens applications, clicks,
> L56: The AI model only proposes an action. It cannot run it. Every action goes through this path:
> L91: Electron desktop app, Python agent, Pydantic, Windows UI Automation, and OpenAI and Google Gemini models.

## 星数曲线

```mermaid
xychart-beta
    title "mikilezen/arsidesk 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 22
    line [5, 13, 18, 19, 20, 21, 20, 19, 18, 18]
```

2026-12-17 5 → 2027-01-02 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6aac05ef66e0` · [字段定义](../../DATASET.md)*
