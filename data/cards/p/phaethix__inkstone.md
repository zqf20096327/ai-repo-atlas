# phaethix/inkstone

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/phaethix/inkstone) · [官网](https://phaethix.github.io/inkstone/) · 个人维护 · 中文 README

**面向创作者的 小说转漫画 生产 Agent，无需 GPU**

Inkstone 接收本地 txt 小说与免费 Agnes API key，以模型驱动的 Agent 循环调度固定漫画流水线工具（分章、抽取、视觉设定、分页、绘制、评审、排版、导出 PDF/CBZ/PNG）。循环而非模型控制预算、人工门、断点恢复与审计追踪；可选编剧/画师/排版/评审四角色 --team 模式。角色一致性经 L1 提示描述与 L2 img2img 冻结肖像实现，L3 PIL/OpenCV 叠加默认关闭。提供一次性批量命令与本地 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 每回合选择一个生产工具，预算/门/断点由循环强制执行
- image/chat/turn/时长四类独立预算，超支即停或暂停
- agent_state.json + agent_trace.jsonl 支持从中断处恢复
- inkstone eval --strict 输出漫画原生指标，缺失证据记为 absent

## 适用场景

- 把长篇小说批量转成分格漫画并导出 CBZ
- 需要人工审核环节控制漫画导出的生产流程
- 无 GPU 环境下用免费模型生成漫画分格
- 对运行轨迹做审计与断点续跑的 Agent 实验

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L11: **Inkstone is a comic-production Agent.** Give it a local `txt` novel and a free
> L33: - **Agent-directed production** — `inkstone agent` runs a model that chooses one
> L81: **This is a vertical Agent, not a framework.** The tool set is the comic

## 星数曲线

```mermaid
xychart-beta
    title "phaethix/inkstone 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `871ed26ef5cd` · [字段定义](../../DATASET.md)*
