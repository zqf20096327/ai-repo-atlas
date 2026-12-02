# cabbage2000-lab/paper-tutor-skills

⭐ 57 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/cabbage2000-lab/paper-tutor-skills) · 个人维护 · 中文 README

**给中文研究生的学术辅导 skill 套件（5 入口 25 命令）**

基于通用 agent skills 标准（SKILL.md + references/）构建的学术辅导技能包，覆盖选题、文献检索、写作、检查、投稿五个命令入口，兼容 Claude Code / Codex / WorkBuddy 等宿主。核心机制包括：引用核验六态（以真实 API 响应为准，不凭模型记忆）、英文接 arXiv/OpenAlex/Semantic Scholar/Crossref 自动检索、中文走 DOI 协商与知网/万方引导混合路径、人机分工披露留痕、升级时备份旧目录。许可为 PolyForm Noncommercial 1.0，禁止商业使用。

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

- 引用存在性核验六态（VERIFIED/RETRACTED/NOT_FOUND 等），以真实 API 响应为准
- 英文接开放 API 自动检索，中文走 DOI 协商 + 知网/万方引导混合路径
- 跨宿主不锁死，编排与断点续跑用纯文件约定
- 生成人机分工披露留痕，声明各来源覆盖方式

## 适用场景

- 研究生选题、文献检索筛选与综述素材整理
- 论文大纲、润色、摘要与绘图代码生成
- 核验稿件参考文献真实性并整理审稿回复
- 投稿材料整理与 AI 使用披露生成

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: Paper-Tutor-Skills 是面向中文研究生与科研工作者的学术辅导技能套件。当前版本 **v0.2.0**；已将原来的细分命令合并为 **5 个命令入口**，对应 5 个 skill 目录：1 个起步导航入口 + 4 个
> L16: Paper-Tutor-Skills 把 AI 定位为**导师与教练**，而不是研究任务的执行者；把 Skill 定位为**学习与实践工具**，而不是一键完成研究的自动化能力；并把软件工程中的结构化、版本控制、过程留痕、可追溯引入
> L104: - **中英双轨检索**：英文文献接开放 API（arXiv、OpenAlex、Semantic Scholar、Crossref）自动检索；中文文献走"自动 + 引导"混合路径——**带中文 DOI 的期刊文献走 DOI 内容

## 星数曲线

```mermaid
xychart-beta
    title "cabbage2000-lab/paper-tutor-skills 星数(近 13 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 45 --> 58
    line [47, 48, 46, 48, 49, 50, 51, 52, 54, 55, 56, 57, 57]
```

2026-10-30 47 → 2026-12-02 57（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1441f0dac03d` · [字段定义](../../DATASET.md)*
