# QuantumLeaps/ai-statechart

⭐ 32 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/QuantumLeaps/ai-statechart) · [官网](https://www.state-machine.com/ai-statechart) · 组织维护

**人机协作的状态机线性记法交互式演示工具**

Quantum Leaps 发布的 Linear Statechart Notation 参考实现演示：以缩进行轮廓（类似文件管理器）绘制层次状态机，图形由不含几何信息的模型按固定规则计算生成。用户可在浏览器中打开 .qmodel 文件、折叠状态、在图或 XML 中编辑并联动高亮，编辑操作以最小模型文本变更实现。无需构建或服务器，打开 index.html 即可运行；手机端只读。配套论文预印本、XML schema 与多个示例模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 状态机绘制为缩进行轮廓，模型不含几何信息，由固定规则计算生成图形
- 图形与 XML 双向联动编辑，共享一套 Undo/Redo
- 纯 JavaScript 实现，浏览器直接打开运行，无需构建或服务器
- 提供 QModel 文件格式 schema 与多个示例模型

## 适用场景

- 在浏览器中交互式查看和编辑层次状态机模型
- 打开 .qmodel 文件演示状态机结构
- 阅读论文图示对应的可交互示例

## 场景标签

 · 领域:软件开发工具/建模与可视化

## 证据(README 行号)

> L10: Interactive demonstration of the Linear Statechart Notation, designed for **collaboration between humans and AI**. 
> L25: - The drawing is computed from the model by fixed rules, so it changes only where the model changes, and a model wr
> L54: This is the first public version (November 2026): the reference implementation described in the paper. Coming next:

## 星数曲线

```mermaid
xychart-beta
    title "QuantumLeaps/ai-statechart 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 7 --> 34
    line [9, 11, 19, 22, 27, 28, 29, 30, 31, 32, 32]
```

2026-12-03 9 → 2026-12-18 32（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `28fca31294e9` · [字段定义](../../DATASET.md)*
