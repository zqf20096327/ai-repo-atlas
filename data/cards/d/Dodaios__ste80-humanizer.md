# Dodaios/ste80-humanizer

⭐ 1,459 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Dodaios/ste80-humanizer) · [官网](https://skills.sh/Dodaios/ste80-humanizer) · 组织维护

**让 AI 生成的文本更像人写的 agent 技能**

一个 agent skill，通过两步处理去除 AI 写作痕迹：第一步按 Wikipedia「AI 写作迹象」目录（blader/humanizer 收录）清除 26 类 AI 特征，第二步按 Karpathy 提出的方法将文本重写至「ASD-STE100 的 80%」，即航空维修文档使用的受控英语。提供 Humanize/Light/Strict 三种模式，支持匹配用户写作风格，并对改写做事实核对（如保留数字与估算状态）。可通过 skills.sh 安装到多个 agent，也可作为 Claude Code 插件或上传至 Claude.ai/Claude Desktop 使用。README 明确表示目标不是绕过 AI 检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pass 1 清除 26 类 AI 写作特征（§1–§26 编号可查）
- Pass 2 按 ASD-STE100 受控英语的 15 条规则重写（S1–S15）
- 三种模式：Humanize（默认）/Light/Strict STE
- 改写后逐句核对事实，按编号报告编辑项

## 适用场景

- 把 AI 生成的文档改得读起来像人写的
- 将技术文档改写成简明英语（STE）风格
- 检测一段文本是否有 AI 痕迹但不改写
- 以自己的写作样本为参照匹配个人文风

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: STE80 Humanizer makes AI-written text read like a careful person wrote it, without changing what it says. It combine
> L84: Once installed, the skill answers to `/ste80-humanizer`. It also starts by itself when you ask to humanize, simplif
> L89: npx skills add Dodaios/ste80-humanizer

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/ste80-humanizer 星数(近 28 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1040 --> 1497
    line [1078, 1105, 1133, 1155, 1168, 1175, 1182, 1190, 1209, 1220, 1233, 1268, 1333, 1363, 1374, 1382, 1390, 1400, 1405, 1420, 1423, 1424, 1427, 1437, 1445, 1452, 1456, 1459]
```

2026-11-24 1,078 → 2026-12-26 1,459（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4ff02533b20a` · [字段定义](../../DATASET.md)*
