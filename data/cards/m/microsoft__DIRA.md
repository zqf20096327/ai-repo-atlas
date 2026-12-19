# microsoft/DIRA

⭐ 44 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/DIRA) · [官网](https://arxiv.org/abs/2612.19155) · 组织维护

**用视觉语言模型 agent 反馈循环对遥感影像做土地覆盖制图**

DIRA 是微软出品的遥感影像标注与制图工具：以 MCP 服务器形式注册到编码 CLI（Copilot CLI/Claude Code/Codex），由编码 agent 生成管线。核心是迭代反馈环——Sampler 选点、多个 Labeler agent 并行会话标注、Encoder 提取特征、Trainer 拟合分类模型，输出 map.tif（类别+置信度）、labels.parquet 标注和 report.md 报告。四个组件接口可替换，支持仅标注不训练。为研究工具，本机运行，需要已登录的编码 CLI 与模型账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sampler→Labeler→Encoder→Trainer 迭代反馈环，模型不确定性指导下轮选点
- 以 MCP 服务器接入 GitHub Copilot CLI/Claude Code/Codex
- 输出 GeoParquet 标注、带置信度的 GeoTIFF 地图与 token 成本报告
- Dataset/Encoder/Trainer/Sampler 四组件接口可替换并附参考实现

## 适用场景

- 对 Sentinel-2 或航拍影像做作物类型/土地覆盖制图
- 半自动标注遥感影像点位并导出 GeoParquet
- 按论文用例复现多作物制图与建筑识别实验
- 仅用 Labeler 做固定点位标注而不训练模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: Distributed Imagery Reasoning Agents (DIRA) is a feedback loop for mapping Earth observation
> L11: Given the broad set of annotation tasks in Earth Observation, DIRA provides flexible tools for the Labelers to inte
> L60: Once `dira --help` lists the available commands, register DIRA as a Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/DIRA 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 13 --> 43
    line [15, 32, 41]
```

2026-12-17 15 → 2026-12-19 41（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `aaae38d03bb7` · [字段定义](../../DATASET.md)*
