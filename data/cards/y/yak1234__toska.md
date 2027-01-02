# yak1234/toska

⭐ 13 · C++ · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/yak1234/toska) · 个人维护

**给数字绘画者的 Krita 分支：AI 画师逐步代笔作画**

基于 Krita master（Qt 6）的分叉，内置 AI 画师：用户在面板中对话，Agent 每次在可撤销图层上落一笔实质性画步，由用户决定保留或改正；规划器分解参考图为步骤，画师逐步执行，视觉模型逐笔检查、评审者以新会话对照计划评审。引擎层增加笔压/倾斜、背景笔画任务与命名区域。当前为 pre-alpha，构建与运行环境为 macOS Apple silicon，需所选画师模型的 API key，从 Releases 下载签名安装包或自行源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Ask/Plan/Agent/Autopilot 四种模式，每步画笔可整体撤销
- 参考图按用途分类（构图/角色相似度/配色等）参与规划
- 视觉模型逐笔自检，评审会话对照计划给出证据
- MCP 服务器允许 Claude Code 等编程 Agent 驱动

## 适用场景

- 与 AI 画师协作，逐笔决定保留或修正来创作数字绘画
- 给参考图指定用途（构图/角色相似度/配色），让 Agent 按计划分步作画
- 限定只在天空中作画等区域化绘制任务
- 通过 MCP 让编程 Agent 自动驱动绘画流程做测试

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Agentic painting inside Krita.** Toska is a fork of Krita (master, Qt 6) with an AI painter built in.
> L20: - **Ask, Plan, Agent and Autopilot.** Ask and Plan only talk. Agent makes one substantial move per message (a whole
> L48: The agents run beside it in a companion app built on Agent Pi, an open-source agent framework. Each chat has a stud

## 星数曲线

```mermaid
xychart-beta
    title "yak1234/toska 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-03 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `09dc56dffe04` · [字段定义](../../DATASET.md)*
