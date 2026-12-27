# katahiromz/XWordGiver

⭐ 17 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/katahiromz/XWordGiver) · [官网](https://katahiromz.web.fc2.com/xword/en/) · 个人维护

**面向纵横字谜作者的 Windows 谜面生成工具**

一款运行于 Windows 的纵横字谜（crossword）数据生成软件。支持从策略预设与词典出发整体生成、从方块图案生成、从指定词表（片假名/字母）生成、手动填格后求解，以及为完成的棋盘添加线索；可输出可在浏览器中游玩与核对答案的 HTML 文件，并支持主题标签过滤词典词条与 LOOKS 外观文件定制样式。采用启发式方法计算，生成耗时与棋盘尺寸、机器性能相关；针对日语字谜优化，拉丁字谜部分图案可能不适用。当前为付费共享软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种生成入口：整体生成、方块图案生成、指定词表生成、手动填格求解
- 生成可在浏览器游玩并核对答案的 HTML 文件（含答案，非保密）
- 基于词典主题标签的季节排除与主题优先
- LOOKS 文件定义谜面外观（颜色、线宽、字体），可拖放复制样式

## 适用场景

- 生成日语纵横字谜数据用于出题或发布
- 从自选单词表构建包含特定词汇的字谜
- 导出 HTML 字谜在网页上供他人作答

## 场景标签

 · 领域:游戏/桌面工具

## 证据(README 行号)

> L92: - It is calculated using heuristic methods, so it may take some time.
> L97: - Sorry to say, this program is optimized for Japanese crossword generation. Some patterns may be improper for Lati

## 星数曲线

```mermaid
xychart-beta
    title "katahiromz/XWordGiver 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `bbf632cd8116` · [字段定义](../../DATASET.md)*
