# shuxiachai/academic-commercialization-agent

⭐ 728 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shuxiachai/academic-commercialization-agent) · [官网](https://academic-agent.cc) · 个人维护 · 中文 README

**面向技术转移场景：把论文转为带引用的商业化评估报告**

多智能体 LLM 流水线，输入研究主题或论文 PDF，产出技术就绪度（TRL）、制造成熟度（MRL）、专利强度、市场可及性与证据置信度的评分卡，附注册来源引用与风险说明。机制上由确定性代码先检索、校验并冻结来源，六个 LLM 阶段仅基于该证据推理，加权总分由代码计算；支持中断续跑的检查点、付费请求回执（24 小时内可恢复）与基准实验协议。技术栈为 CrewAI、FastAPI、无构建 JavaScript 前端，MIT 许可，README 明确声明报告不构成法律/投资等尽职调查。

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

- 六阶段 LLM 仅基于冻结来源注册表推理，加权总分由代码计算
- 中断运行从最后校验检查点恢复为关联新运行，付费请求有回执
- 发布冻结基准（10 主题×3 次）与留出检查的协议、结果与勘误
- 提供免 key 本地只读 UI demo，不调用模型或搜索

## 适用场景

- 技术转移办公室判断是否许可某项研究技术
- 对研究论文做 TRL/专利/市场的初步分诊评估
- 复现或扩展其发布的评估基准实验

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Paper in, cited commercialization triage out.** A multi-agent LLM pipeline
> L70: - Deterministic code retrieves and validates sources first; six LLM stages
> L122: |Delivery|FastAPI, vanilla HTML/CSS/ES modules, Docker and Railway; one application replica|

## 星数曲线

```mermaid
xychart-beta
    title "shuxiachai/academic-commercialization-agent 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 586 --> 880
    line [811, 812, 813, 815, 810, 811, 785, 789, 790, 856, 840, 835, 839, 615, 610, 612, 615, 630, 651, 645, 668, 695, 715, 728]
```

2026-11-29 811 → 2026-12-28 728（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `33fd4e117489` · [字段定义](../../DATASET.md)*
