# aziz-boujaada/JobPilot-AI

⭐ 6 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/aziz-boujaada/JobPilot-AI) · 个人维护

**求职者用的自托管投递自动化：生成定制简历并需人工批准**

基于 n8n 工作流的自托管求职自动化系统：粘贴职位描述后由 AI Agent 分析需求、计算候选人匹配度、生成个性化 LaTeX 简历并编译为 PDF、撰写申请邮件，经用户批准且招聘邮箱校验通过后经 Gmail 发送，并用 Google Sheets 记录投递与跟进日期。部署依赖 Docker Compose，AI 推理使用 Groq API，内置人工审批机制与多项编译容器安全限制。默认简历版式为法语标题。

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

- 分析职位描述并生成个性化 LaTeX 简历与 PDF
- 发送前强制人工批准与招聘者邮箱校验
- Gmail 发送与 Google Sheets 投递追踪集成
- Docker 自托管，含编译容器资源与超时限制

## 适用场景

- 批量申请职位时为每个岗位生成定制简历
- 通过聊天界面半自动完成投递流程并人工把关
- 用 Google Sheets 集中追踪投递状态与跟进日期

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L16: It analyzes job descriptions, evaluates candidate
> L57: |Groq|AI inference|

## 星数曲线

```mermaid
xychart-beta
    title "aziz-boujaada/JobPilot-AI 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-03 4 → 2026-12-09 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8e630d2a299b` · [字段定义](../../DATASET.md)*
