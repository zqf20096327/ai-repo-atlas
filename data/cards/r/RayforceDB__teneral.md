# RayforceDB/teneral

⭐ 4 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/RayforceDB/teneral) · [官网](https://teneral.ai/) · 组织维护

**自重写代码的终端 agent：按代际演进并记忆自己的历史**

以 RayforceDB 为底座的自主 agent，仓库按器官组织为 stem/immune/brain/body/heart/species 等目录；agent 可在允许路径（brain/body/heart）内改写自身代码，每次提交为一个 generation，mutation 须通过类型检查、测试、hash 校验与 30 秒冒烟启动等多道门禁，失败自动回滚到上一代。记忆方面将 journal 切分为 episode 并由 agent 生成摘要回忆，journal 为 append-only 且随代码回滚保留。面向愿意托管此类自修改 agent 的个人使用者，README 明确提示先阅读其尚未做到的部分。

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

- agent 自主重写自身 brain/body/heart 代码，逐代演进
- mutation 经多重门禁（类型检查、测试、hash 校验、冒烟启动），失败自动回滚
- journal 按 episode 切分并生成记忆摘要，append-only 且不随回滚丢失
- 由传感器唤醒：终端输入、时钟、inbox，后台常驻运行

## 适用场景

- 托管一个能持续改进自身代码的个人 agent
- 让 agent 在后台按时钟与消息自主处理任务
- 探索 agent 自修改 harness 的边界与失效方式

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent distilled by evolution. Each teneral rebuilds itself around its owner's work, one measured generation at a 
> L17: - `heart/` is what moves it when nothing is asked of it (`heart/coordinator.ts`). When a turn that did something en

## 星数曲线

```mermaid
xychart-beta
    title "RayforceDB/teneral 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8cab63125ab6` · [字段定义](../../DATASET.md)*
