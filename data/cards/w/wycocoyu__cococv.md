# wycocoyu/cococv

⭐ 195 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wycocoyu/cococv) · [官网](https://cococv.cn) · 个人维护 · 中文 README

**给求职者用 AI 从简历材料生成可编辑的高清 LaTeX PDF 简历**

开源的 AI 简历平台与 LaTeX 编辑器，提供网页工作台与本地 Agent Skill 两条路径：本地侧通过 skills/resume-agent/ 纯标准库脚本，在 Codex、Claude Code、Cursor 等宿主中整理材料、离线诊断评分并生成结构化简历；网页侧提供 AI 助手完成对话成稿、PDF/图片解析导入与 ATS 诊断改写，服务端 XeLaTeX 编译直出可复制检索的一页纸 PDF。免登录免费导出，支持 BYOK 与隐私脱敏；云端编译无需本机 TeX，本机离线编译需已有完整 CLI 与 XeLaTeX 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 宿主无关的 Agent Skill，纯标准库脚本仅需 Python 3.10+
- XeLaTeX + HTML 双渲染引擎，27 套实时模板与 5 套皮肤
- 离线 diagnose 输出结构评分、分级问题与面试风险，缺失数据标【待补】
- 隐私模式自动匿名化姓名、手机号、邮箱与证件号

## 适用场景

- 从现有 PDF/简历分轮问答生成一套 LaTeX 一页纸简历
- 在 Codex/Claude Code 等本地 AI 宿主里用 Skill 整理简历材料
- 对简历做 ATS 诊断并按建议逐条改写
- 自部署团队内部简历生成服务

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: ### AI 简历工作室 · 本地 Skill 成稿、离线诊断与 XeLaTeX 一页纸高清直出
> L28: - **Skill-First · CLI & Agent Skill**：优先在本地 AI 宿主使用宿主无关的 `skills/resume-agent/`（纯标准库脚本，仅需 Python 3.10+），也提供 `cococv
> L83: **主流程：本地 AI 宿主 + Skill 整理材料 → `validate` 校验与离线 `diagnose` → 明确同意后 `handoff` 生成 60 分钟云端链接 → 可视化工作台（Visual Workspace）

## 星数曲线

```mermaid
xychart-beta
    title "wycocoyu/cococv 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 184 --> 196
    line [185, 186, 187, 188, 189, 190, 191, 192, 193, 195, 195]
```

2026-11-23 185 → 2026-12-22 195（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb6cf0b03362` · [字段定义](../../DATASET.md)*
