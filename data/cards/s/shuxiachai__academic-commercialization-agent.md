# shuxiachai/academic-commercialization-agent

⭐ 835 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shuxiachai/academic-commercialization-agent) · [官网](https://academic-agent.cc) · 个人维护 · 中文 README

**把研究论文转为带引用的商业化/技术转移评估报告**

基于 CrewAI 与 FastAPI 的多 agent 流水线：输入研究主题或论文 PDF，先由确定性代码检索、校验并冻结来源，再由六个 LLM 阶段在冻结证据上推理，输出 TRL、MRL、专利强度、市场可及性与证据置信度评分卡，加权总分由代码计算而非模型。支持检查点恢复中断运行、付费请求回执、Markdown/PDF 导出与运行对比；仓库内含基准协议与 held-out 结果。README 声明报告仅支持研究分诊，不构成技术、法律或投资尽调。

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

- 确定性检索→冻结来源→六阶段 LLM 推理，评分由代码加权计算
- 中断运行从检查点恢复为新关联运行，付费请求有 24 小时回执
- 基准协议与 held-out 检查（10 主题×3 次重复）随仓库公开
- 提供无密钥本地只读演示与本地 MCP 服务器读取样例报告

## 适用场景

- 技术转移办公室评估是否许可某项技术
- 对研究课题做专利、制造与市场维度的文献分诊
- 中断的分析运行从检查点恢复并保留原运行记录

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Paper in, cited commercialization triage out.** A multi-agent LLM pipeline
> L51: Built with Python, CrewAI, FastAPI and a build-free JavaScript client.
> L72: - Deterministic code retrieves and validates sources first; six LLM stages

## 星数曲线

```mermaid
xychart-beta
    title "shuxiachai/academic-commercialization-agent 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 586 --> 880
    line [813, 815, 810, 811, 785, 789, 790, 856, 840, 835, 839, 615, 610, 612, 615, 630, 651, 645, 668, 695, 715, 728, 808, 835]
```

2026-12-02 813 → 2027-01-01 835（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ad274094b931` · [字段定义](../../DATASET.md)*
