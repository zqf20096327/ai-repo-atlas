# vanyu0710/Varen-AI-CAD

⭐ 66 · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/vanyu0710/Varen-AI-CAD) · [官网](https://vanyu0710.github.io/Varen-AI-CAD/) · 个人维护 · 中文 README

**面向机械工程师的 AI CAD 建模 Agent，一句话生成可复核装配**

Varen CAD 是面向概念设计与快速原型的 AI CAD 建模 Agent：接收一句话需求后执行调研计算、结构化提问、BOM 计划审批，再逐件生成参数化 B-Rep 几何并导出装配 STEP/STL。几何验证与干涉检查不过关即拒绝交付，过程可回放，数据可保存在本地 work/ 目录。当前仅支持 Windows，处于封闭 Beta，面向机械、机器人和硬件团队，输出需人工工程复核，production_ready 始终为 false。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成参数化 B-Rep 几何（OpenCascade 7.9.3 内核），保留特征图与操作历史
- Agent 工作流含调研、提问、BOM 审批硬门控与逐件建模
- 几何与干涉检查不过关阻止交付，失败生成结构化报告
- 支持 OpenAI-compatible 端点与本地任务数据保存

## 适用场景

- 从一句话需求生成机械零件与装配模型
- 对数据敏感的机械/硬件团队本地管理任务数据
- 多模态视觉回路下核对 Agent 建模结果

## 场景标签

 · 领域:机械设计/CAD 工具

## 证据(README 行号)

> L5:  AI CAD 建模 Agent： 一句话需求进来，先调研计算、结构化提问、出 BOM 计划待你批准，再逐件完成真实 CAD 建模与装配，导出 STEP——参数化 BRep，不是图片或网格。
> L59: ### 2. Agent 工作流，不是一次性生成
> L71: Agent 通过受约束的内核操作和结构化 `StepResult` 反馈工作，不会直接获得一个可以随意执行任意 CAD Python 的黑盒环境。

## 星数曲线

```mermaid
xychart-beta
    title "vanyu0710/Varen-AI-CAD 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-12-02", "2026-12-07", "2026-12-12"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 66, 66]
```

2026-11-13 65 → 2026-12-12 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a47854667e00` · [字段定义](../../DATASET.md)*
