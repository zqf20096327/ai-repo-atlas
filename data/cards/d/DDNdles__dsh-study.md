# DDNdles/dsh-study

⭐ 3 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DDNdles/dsh-study) · 个人维护 · 中文 README

**DSH 平台的刷题/错题复盘与试卷、PPT 生成插件**

面向 DeepSeek Harness 与词元工坊的双通道学习插件：通道一为零模型工作台，点选课程/知识点/题型直接生成试卷 PDF 与讲评 PPT；通道二通过 /study 指令与大模型协作，支持自然语言出卷、错题录入与红字点评。题库经 Schema 与 SHA-256 校验后存于本地 SQLite FTS5 索引，复习采用 SM-2 调度，XeLaTeX 可选支持一键自动安装。插件不内置任何真题数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零模型通道：点选生成试卷 PDF 与讲评 PPT，不依赖大模型
- /study 指令接入 6 个 study_* 原生工具供大模型协作
- SM-2 错题本与 SQLite FTS5 本地题库检索
- ustc-exam/gaokao PDF 与 review-classic PPTX 三种导出模板

## 适用场景

- 从本地或 GitHub 题库离线组卷并导出可打印试卷
- 拍照/文字录入错题并按 SM-2 复盘巩固
- 为大模型协作生成讲评课件与易错点点评

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L20: 面向 **DeepSeek Harness (DSH)** 与 **词元工坊（TokenWorks）** 的**通用双通道刷题、错题复盘与试卷 / PPT 生成插件**。适配任意学科的本地私有题库、GitHub 仓库或 HTTP 
> L30: |**通道一：零模型直出工作台**|左侧边栏「学习」面板|**不参与**|点选课程/知识点/题型/答案来源，一键生成并在线预览标准考试卷 PDF 与讲评 PPT；管理多源题库与 SM-2 错题本|

## 星数曲线

```mermaid
xychart-beta
    title "DDNdles/dsh-study 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `98f041b36eb9` · [字段定义](../../DATASET.md)*
