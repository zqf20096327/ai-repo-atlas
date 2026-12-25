# QuantumLeaps/ai-statechart

⭐ 32 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/QuantumLeaps/ai-statechart) · [官网](https://www.state-machine.com/ai-statechart) · 组织维护

**面向人机协作的线性状态图记法交互式演示工具**

Linear Statechart Notation 的参考实现演示：将层次状态机绘制为类似文件浏览器的缩进行大纲，图形由不含几何信息的模型按固定规则计算，因此模型变更处即图形变更处。支持在图形中编辑状态与转移、折叠/展开复合状态、切换大纲层级，图形与 XML 双向联动并共享 Undo/Redo。打开 index.html 即可在浏览器运行，无需构建或服务器；手机上为只读。附带 QModel XML 格式的读写器、校验器与 XSD schema，以及多个示例模型。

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

- 无几何模型按固定规则计算绘制，AI 编辑的模型可立即出图
- 折叠不移动泳道，折叠态用空心圆点/空心箭头标记隐藏端点
- 图形编辑与 XML 文本编辑双向联动，统一 Undo/Redo
- 纯 JavaScript 实现，浏览器直接打开运行，亦可在 Node 中运行

## 适用场景

- 以大纲形式查看和编辑层次状态机模型
- 让 AI 助手编写或修改状态机 XML 后立即可视化验证
- 教学或论文中展示状态机记法的对照示例

## 场景标签

 · 领域:软件建模/开发工具

## 证据(README 行号)

> L10: Interactive demonstration of the Linear Statechart Notation, designed for **collaboration between humans and AI**. 
> L26: - The drawing is computed from the model by fixed rules, so it changes only where the model changes, and a model wr
> L45: |`index.html`|The demo: open it in a web browser (no build, no server needed).|

## 星数曲线

```mermaid
xychart-beta
    title "QuantumLeaps/ai-statechart 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-25"]
    y-axis "stars" 7 --> 34
    line [9, 11, 19, 22, 27, 28, 29, 30, 31, 32, 32]
```

2026-12-03 9 → 2026-12-25 32（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a92953d660df` · [字段定义](../../DATASET.md)*
