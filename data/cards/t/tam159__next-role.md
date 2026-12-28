# tam159/next-role

⭐ 71 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**求职者上传简历与 JD，多智能体生成定制简历与面试准备材料**

NextRole 是一个面向求职/内部晋升的 GenAI 应用：用户上传简历和目标职位描述（或 JD URL），多智能体系统结合网络调研重写简历并渲染 PDF、生成 STAR 故事库与逐轮面试计划、输出当日速查卡。内置聊天式迭代编辑与文件工作区，支持运行时切换 LLM。整套栈（前端、后端、Postgres、Redis、对象存储及 ClickHouse/Dagster/Cube/Superset 分析栈）通过 Docker Compose 部署，需配置 Google、Tavily/TinyFish、LlamaParse 等 API key。MIT 许可，可自托管或使用其托管站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体生成定制简历 PDF（rendercv 渲染，可再编辑）
- 粘贴 JD URL 自动提取职位信息并做公司与岗位调研
- 按 1 月/2 周/3 小时生成时间盒式面试准备计划
- 运行时在应用内切换主/子智能体模型，无需重建

## 适用场景

- 针对具体 JD 定制简历并导出 PDF
- 准备外聘或内部晋升的多轮面试
- 自动完成目标公司的背景调研
- 自托管并按用量配额给团队共享部署

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L35: Preparing for an interview takes hours of tedious resume tailoring and company research. **NextRole automates the h

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-28"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 71]
```

2026-11-29 69 → 2026-12-28 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fda03fe3f1c3` · [字段定义](../../DATASET.md)*
