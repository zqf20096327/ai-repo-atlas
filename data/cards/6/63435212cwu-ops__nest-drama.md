# 63435212cwu-ops/nest-drama

⭐ 70 · Python · AGPL-3.0 · 推送 2026-10-30 · [GitHub](https://github.com/63435212cwu-ops/nest-drama) · [官网](https://github.com/63435212cwu-ops/nest-drama/releases/latest) · 个人维护 · 中文 README

**给小说作者的单元故事引擎：独立角色模拟体驱动剧情**

单元故事创作引擎：作者导入世界观、人物设定、大纲等材料，引擎提取情节脊柱（必达/弹性节拍）与每角色三张卡（核心/语气/心理），随后每轮由舞台经理选取驱动者与目标，各角色作为隔离 agent 只见其应见的信息并按性格行动；supervisor 判断行为合理性，零 token linter 消除机械 AI 痕迹，数值账本保持数字一致，节拍通过世界内因果汇聚。纯 Python 标准库零第三方依赖，数据与密钥留在本机，需用户自备 OpenAI 兼容端点的连接信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个角色是隔离 agent，只见应见信息、按自身人格行动
- 三层反 AI 痕迹机制：零 token linter、定点补丁、supervisor
- 太阳系式 3D 星系图随剧情生长，双击进入单角色星系
- 材料导入支持 txt/md/docx/epub 等多种格式

## 适用场景

- 为长篇/中篇小说生成单元故事与分卷情节
- 导入已有章节在世界中继续推进创作
- 随时暂停、访谈角色或注入事件干预剧情

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: A unit-story creation engine: build a world for your work, then let independent characters act inside it and drive 
> L41: 2. **Run** — each round a stage manager picks a driver and a target; every character is an isolated agent that sees
> L32: 1. In the console, enter your LLM connection (any OpenAI-compatible endpoint: URL / model / key)

## 星数曲线

```mermaid
xychart-beta
    title "63435212cwu-ops/nest-drama 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-12-01"]
    y-axis "stars" 56 --> 71
    line [61, 63, 64, 65, 57, 68, 69, 70, 70]
```

2026-10-29 61 → 2026-12-01 70（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ba14922d1cb8` · [字段定义](../../DATASET.md)*
