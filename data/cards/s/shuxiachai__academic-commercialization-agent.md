# shuxiachai/academic-commercialization-agent

⭐ 615 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/shuxiachai/academic-commercialization-agent) · [官网](https://academic-agent.cc) · 个人维护 · 中文 README

**面向技术转移决策者的论文商业化评估多智能体工具**

多智能体 LLM 流水线：输入研究主题或论文 PDF，先由确定性代码检索、校验并冻结来源注册表，再由六个 LLM 阶段在该证据上推理，加权总分由代码计算。评分卡覆盖 TRL、MRL、专利强度、市场可及性与证据置信度，输出带引用的风险与结论段落。支持检查点恢复中断运行、付费请求收据（24 小时内可恢复）、Markdown/PDF 导出与运行对比。基于 Python、CrewAI、FastAPI 与免构建前端，需自备 LLM 与搜索 API key；README 明确声明报告仅支持研究分诊，不构成法律或投资尽职调查。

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

- 确定性检索→冻结证据→六阶段 LLM 推理的流水线，加权评分由代码计算
- 中断运行从已校验检查点恢复为关联新运行，付费请求带 24 小时可恢复收据
- 公开基准与留出集测试：10 主题×3 次重复、多模型抽检与拓扑消融实验
- 支持 OpenTelemetry/OpenInference 追踪导出到 Phoenix

## 适用场景

- 技术转移办公室评估某项研究是否值得许可转化
- 对研究主题生成带引用的 TRL/专利/市场评分卡
- 对比两次运行结果辅助分诊决策

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Paper in, cited commercialization triage out.** A multi-agent LLM pipeline
> L70: - Deterministic code retrieves and validates sources first; six LLM stages
> L49: Built with Python, CrewAI, FastAPI and a build-free JavaScript client.

## 星数曲线

```mermaid
xychart-beta
    title "shuxiachai/academic-commercialization-agent 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 586 --> 880
    line [814, 817, 819, 810, 811, 812, 813, 815, 810, 811, 785, 789, 790, 856, 840, 835, 839, 615, 610, 612]
```

2026-11-20 814 → 2026-12-19 612（-202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0b8b73e18062` · [字段定义](../../DATASET.md)*
