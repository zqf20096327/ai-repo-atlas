# dev-gaspar/jobhunter

⭐ 14 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dev-gaspar/jobhunter) · [官网](https://dev-gaspar.github.io/jobhunter/) · 个人维护

**求职者用：自动抓取 LinkedIn 职位并用 AI 生成定制简历与投递邮件**

面向求职者的 CLI 工具（另有 Windows 桌面安装版），流程为：用 Playwright 持久会话抓取 LinkedIn 帖子并提取招聘者邮箱，Gemini 四个 Agent 分别完成职位过滤、按职位定制 PDF 简历、撰写申请邮件、优化搜索关键词，经用户确认后通过 Gmail SMTP 发送简历附件。提供 dry-run、发送前预览、黑名单、30 天去重、CSV/JSON 导出与应用历史等功能。依赖 LinkedIn 登录会话，简历生成声明不虚构未在真实档案中出现的技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini 多 Agent 流水线：过滤、简历生成、邮件撰写、搜索词优化
- Playwright 持久会话抓取 LinkedIn，运行系统真实 Chrome
- 4 种 ATS 归一化的 PDF 简历模板（ReportLab 生成）
- dry-run、发送前预览、公司黑名单与 30 天重复投递拦截

## 适用场景

- 我想批量申请 LinkedIn 上匹配我背景的职位
- 让 AI 根据每个职位重写我的简历要点
- 投递前逐封预览或先用 dry-run 只生成不发送

## 场景标签

`多智能体` `浏览器自动化` `网页抓取` · 领域:Agent 开发

## 证据(README 行号)

> L7: Herramienta CLI que automatiza la busqueda de empleo en LinkedIn. Escanea publicaciones, identifica ofertas relevant
> L181: 6. **CV personalizado**: Otro agente de IA genera un CV en PDF adaptado a cada oferta especifica, reescribiendo tu
> L194:  ├── Gemini API (4 agentes de IA, modelo configurable)

## 星数曲线

```mermaid
xychart-beta
    title "dev-gaspar/jobhunter 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eb2afe32e9a8` · [字段定义](../../DATASET.md)*
