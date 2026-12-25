# cabbage2000-lab/paper-tutor-skills

⭐ 58 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/cabbage2000-lab/paper-tutor-skills) · 个人维护 · 中文 README

**中文研究生全流程学术辅导 skill 套件，强调引用核验与诚信边界**

面向中文研究生与科研工作者的学术辅导技能包，基于通用 agent skills 标准（SKILL.md + references/），可安装到 Claude Code / Codex / WorkBuddy 等宿主。提供 5 个命令入口覆盖选题、文献检索、写作、检查与投稿；引用核验以真实 API 响应为准（arXiv、OpenAlex、Crossref 等），输出六种核验状态；明确划定不代写、不编造、不规避 AI 检测等边界。v0.2.0 起将细分命令合并为 5 个入口，通过安装脚本或插件市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 个命令入口覆盖选题→检索→成文→评审→投稿全链路
- 引用核验六态（VERIFIED/RETRACTED 等），以真实 API 响应为准
- 中英双轨文献检索，中文 DOI 自动取题录并声明各来源覆盖方式
- 跨宿主不锁死，编排与断点续跑用纯文件约定

## 适用场景

- 论文写作前核验参考文献是否真实存在、是否撤稿
- 系统检索中英文文献并整理综述素材
- 搭建可中断续接的标准科研工作目录并留痕人机分工
- 整理投稿材料与 AI 使用披露

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: Paper-Tutor-Skills 是面向中文研究生与科研工作者的学术辅导技能套件。当前版本 **v0.2.0**；已将原来的细分命令合并为 **5 个命令入口**，对应 5 个 skill 目录：1 个起步导航入口 + 4 个
> L16: Paper-Tutor-Skills 把 AI 定位为**导师与教练**，而不是研究任务的执行者；把 Skill 定位为**学习与实践工具**，而不是一键完成研究的自动化能力；并把软件工程中的结构化、版本控制、过程留痕、可追溯引入
> L110: - **中英双轨检索**：英文文献接开放 API（arXiv、OpenAlex、Semantic Scholar、Crossref）自动检索；中文文献走"自动 + 引导"混合路径——**带中文 DOI 的期刊文献走 DOI 内容

## 星数曲线

```mermaid
xychart-beta
    title "cabbage2000-lab/paper-tutor-skills 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-19", "2026-12-25"]
    y-axis "stars" 53 --> 59
    line [54, 55, 56, 57, 58, 58]
```

2026-11-26 54 → 2026-12-25 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `df1a6810ab4a` · [字段定义](../../DATASET.md)*
