# adeerkhan/vitruvius

⭐ 13 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/adeerkhan/vitruvius) · [官网](https://adeerkhan.github.io/vitruvius/) · 个人维护

**面向工程师的研究 agent 工具包：生成可溯源的工程简报**

面向编码 agent 的开源技能工具包，将工程问题转化为带证据的研究简报：打开规范来源与项目工件、起草决策优先的简报、由独立盲验证器核验结论、写入 brief/provenance/problem-anchor 三类输出，并以 verified/partial/blocked 等状态标记不确定性。通过 Agent Skills 宿主或 npm 安装器部署到 OpenCode/Claude/Cursor 等宿主，提供 27 个命令。README 明确其仅限研究用途，不构成工程签核或合规证书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个命令覆盖工程研究、核验、标准查询、文献综述、工件阅读等场景
- 独立盲验证器 fail-closed 核验，写手不自评
- 每个输出附 hash 锚定的溯源记录与不确定性标记
- 发布 verifier 对抗测试等自测结果（80%/90% 判定正确率）

## 适用场景

- 核验某个梁连接是否满足抗剪规范要求
- 对照实现审计文档或查找规范条款
- 综述学术文献并比较设计备选方案
- 让 agent 读取 PDF、图纸或规格说明并溯源到 path:line

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  An open-source toolkit for coding agents that turns engineering questions into
> L83: OpenCode, with the self-contained core runtime:

## 星数曲线

```mermaid
xychart-beta
    title "adeerkhan/vitruvius 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd2cda7c1c38` · [字段定义](../../DATASET.md)*
