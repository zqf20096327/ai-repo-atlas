# yaojingang/jobai

⭐ 29 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yaojingang/jobai) · 个人维护 · 中文 README

**给招聘团队用的 AI 初面系统：候选人自带 AI 工作台完成结构化初面**

面向企业招聘场景的初面系统，采用 BYO-AI 模式：候选人将面试指令粘贴到自己的 AI 工作台完成 10 道分层追问，通过 MCP、HTTP API 或离线 JSON 粘贴三级通道提交。后台剥离姓名手机号后调用评分模型多维打分（A/B/C/D 分级），支持多岗位配置、AI 生成岗位页与面试协议、招聘漏斗管理、飞书集成与阿里云短信通知。MIT 许可，可企业内部部署。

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

- BYO-AI 初面：兼容主流 AI 客户端，MCP/HTTP/离线 JSON 三级提交通道
- 脱敏评分：提交前剥离姓名手机号，AES-256-GCM 加密存储联系方式
- 模型路由：后台热插拔 DeepSeek/Claude/OpenAI 兼容网关，按任务独立路由
- jobai CLI 支持前端零停机发布、面试协议热更新与秒级回滚

## 适用场景

- 为运营/增长/产品/研发岗位批量执行 10–15 分钟结构化 AI 初面
- 多岗位招聘漏斗的全流程管理与多 HR 协作
- 通过飞书群机器人接收日报与候选人进度通知

## 场景标签

 · 领域:HR 科技/招聘自动化

## 证据(README 行号)

> L3: > **AI-Native First-Round Recruiting & Interview Agent System**
> L22: 4. 后台自动剥离姓名与手机号后交由评分模型（DeepSeek / Claude / 任意 OpenAI 兼容网关 / Mock）进行多维打分、证据摘录与推荐分级（A / B / C / D），并实时通知招聘团队。
> L51:  - 后台「系统设置 → 模型配置」支持热插拔多供应商（DeepSeek、Anthropic Claude、OpenAI 兼容聚合网关），支持按任务（初面评分 / 简历初筛 / AI 建岗）独立路由。

## 星数曲线

```mermaid
xychart-beta
    title "yaojingang/jobai 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 12 --> 30
    line [13, 14, 15, 16, 17, 24, 29, 29]
```

2026-12-10 13 → 2027-01-02 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7ed10d2cf49f` · [字段定义](../../DATASET.md)*
