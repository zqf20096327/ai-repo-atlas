# Dagbegnon229/opportunity-hunter

⭐ 18 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Dagbegnon229/opportunity-hunter) · 个人维护

**帮学生和开发者自动搜集奖学金/远程职位并代写求职信的 Claude agent**

基于 Claude 的开源研究 agent，每 12 小时（或按需）从 Opportunity Desk、We Work Remotely 等公开源抓取奖学金、fellowship 与远程技术职位，按用户画像过滤去重后交由 Claude 分析资格、相关度与诈骗风险，并仅依据用户档案事实生成求职信；发送前由第二次独立 Claude 调用复核，fail-closed。可部署在 n8n（一键 deploy.py）或本地 Node.js 直接运行，另含基于 Playwright 的表单代填机器人（默认 dry-run），自动投递需显式开启并有限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 分析+生成求职信，第二次独立 Claude 调用复核，fail-closed 阻断可疑发送
- 检测招聘方反 AI 指令（多语言/隐藏文本）与提示注入，命中则不自动投递
- 支持 n8n 一键部署、Claude Code 引导部署或本地 Node.js 运行三种方式
- 可选 Playwright 表单机器人，每张表单截图并遵守硬性限制（不建账号/不解验证码）

## 适用场景

- 定期收到匹配个人背景的奖学金与远程职位邮件摘要
- 为筛出的机会生成仅基于真实档案的求职信
- 低分低风险机会开启自动邮件投递（每日限 3 封）
- 让表单机器人以 dry-run 模式代填在线申请表并人工确认

## 场景标签

`浏览器自动化` `工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source AI research agent, powered by Claude, that finds scholarships, fellowships, programs and tech jobs 
> L17: 3. **Analyses** each offer with **Claude**:
> L21: 4. **Reviews** every letter with a second, independent Claude call before anything is sent. It is fail-closed: any 

## 星数曲线

```mermaid
xychart-beta
    title "Dagbegnon229/opportunity-hunter 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-20", "2026-12-23"]
    y-axis "stars" 10 --> 19
    line [11, 15, 16, 17, 18, 18]
```

2026-12-03 11 → 2026-12-23 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `60968e309070` · [字段定义](../../DATASET.md)*
