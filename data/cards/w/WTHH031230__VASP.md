# WTHH031230/VASP

⭐ 21 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/WTHH031230/VASP) · [官网](https://wthh031230.github.io/VASP/) · 组织维护

**面向科研人员的论文 PDF 自动生成学术海报的 Agent 工具**

VASP 将科学论文 PDF 转为可打印 PDF 海报与可编辑 PPTX。两阶段机制：SemParser 通过文本 LLM 分配行角色并用确定性区域生长计算图边界，生成标准化资产包；VisComposer 基于 Playwright DOM 闭环做多轮版式精修与断言校验。以自包含 SKILL.md Agent Skills 形式嵌入 Claude Code、Codex CLI、Antigravity、Pi、Cursor、OpenCode 等编码代理，另提供 CLI 流水线用于复现论文基准与消融实验，支持 5 种执行后端及 Vertex AI 基准评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段流水线：SemParser PDF 解析 + VisComposer 闭环版式合成
- 自包含 SKILL.md 技能包可在多款编码代理中直接使用
- 导出印刷 PDF 与原生可编辑 PPTX，支持横竖版式与人机交互编辑
- 随附 948 个人工标注图框与 100 图完整性基准数据

## 适用场景

- 把自己的论文 PDF 一键生成会议海报
- 在 Claude Code/Cursor 等编码代理里调用海报生成技能
- 复现论文的海报生成基准评测与消融实验

## 场景标签

`科研工具` `模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L1: # VASP: Visual-Anchored Agent for Scientific Poster Generation
> L32: - **[2026-11-26]** `feature` **VASP Agent Skills (`vasp-semparser` & `vasp-viscomposer`)** are open source — drop-i
> L39: - **Drop-In Agent Skills (`PDF → Print PDF + Editable PPTX`):** Both stages are packaged as self-contained `SKILL.m

## 星数曲线

```mermaid
xychart-beta
    title "WTHH031230/VASP 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-03 15 → 2027-01-01 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ab3a01f48dc5` · [字段定义](../../DATASET.md)*
