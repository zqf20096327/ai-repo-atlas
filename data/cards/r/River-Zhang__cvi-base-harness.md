# River-Zhang/cvi-base-harness

⭐ 13 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/River-Zhang/cvi-base-harness) · [官网](https://river-zhang.github.io/code-native-visual-intelligence/) · 组织维护 · 中文 README

**评测多模态模型能否写程序正确绘制视觉预测的基准框架**

浙江大学团队的 CVI 基准测试 harness：向多模态模型发送任务提示与输入图像，模型返回使用 NumPy 与四种绘图原语的 Python 代码，固定渲染器执行笔触，评测器对生成的像素或光流场打分，覆盖分割、光流、深度、法线、图像编辑与文生图共 420 个用例（280 个开箱即用）。提供本地回放示例（CPU、Python 3.10+、无 API 调用）、单用例运行、完整基准与论文 leaderboard 复现流程；模型生成程序的执行需 Linux 主机与 bubblewrap 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型返回绘图程序代码，固定渲染器执行、评测器打分像素/光流
- 420 用例 × 3 种子（1,260 次运行），支持断点复用已完成工作
- 七项任务本地评分，编辑/生成任务可配置裁判得九项指标与 VPS 总分
- 本地回放示例不调用 API，CPU 即可运行

## 适用场景

- 评测自己的多模态模型在视觉预测任务上的程序生成能力
- 复现论文中 12 个基座模型的 leaderboard 成绩
- 离线回放归档的绘图程序并核对渲染结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: Can a multimodal language model write a program that draws a correct visual prediction? In the base harness, the mo
> L60: CVI-Bench covers four segmentation tasks, optical flow, depth, surface normals, image editing and text-to-image gen
> L79: ## 3. Reproduce the paper’s base-model leaderboard

## 星数曲线

```mermaid
xychart-beta
    title "River-Zhang/cvi-base-harness 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 15
    line [5, 6, 7, 8, 11, 13, 14, 13, 13]
```

2026-12-13 5 → 2027-01-01 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `591ea4a5f59c` · [字段定义](../../DATASET.md)*
