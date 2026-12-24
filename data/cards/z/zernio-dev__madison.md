# zernio-dev/madison

⭐ 168 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zernio-dev/madison) · [官网](https://www.madison.sh) · 组织维护

**自托管 AI agent：监控并管理 Google 与 Meta 广告账户**

面向付费媒体的开源 AI agent，通过 Zernio Ads API 读取 Google Ads 与 Meta Ads 账户，按小时/天/周扫描并报告问题、在聊天中回答投放数据问题、基于公司资料文件夹撰写广告文案、按计划执行例行任务。所有广告修改仅暂存，需用户在 web 应用中批准（可开启例外规则，一键暂停）。提供云端版本与自托管版本（npm/安装脚本/git clone 三种途径，Docker 运行），许可为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定期扫描广告账户并按严重程度报告待处理问题
- 生成的广告修改仅暂存，需用户批准，支持一键暂停自动规则
- 基于公司文件夹（公司大脑）生成符合品牌调性的广告文案
- 支持 Claude Code/Codex/Gemini CLI 等代理式自动安装

## 适用场景

- 自动巡检 Google 与 Meta 广告账户并发现投放问题
- 通过聊天查询投放数据并让 AI 撰写广告文案
- 把重复的投放操作写成定时执行的例行任务
- 自托管运行以控制数据与权限边界

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Madison is an open source AI agent for your Google and Meta ads
> L43: - **It watches.** Sweeps read your Google Ads and Meta Ads accounts every hour, day and week, and report what needs
> L47: - **It does not change ads by itself.** It stages each ad change, and you approve or reject it in the web app. The 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8c3703444e25` · [字段定义](../../DATASET.md)*
