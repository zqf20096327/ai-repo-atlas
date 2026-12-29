# merchantprotocol/sulla-desktop

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/merchantprotocol/sulla-desktop) · [官网](https://sulladesktop.com) · 组织维护

**给企业/个人的桌面 AI 行政助理：用自然语言生成并运行持久自动化**

基于 Electron 与 Lima VM 的桌面应用：用户用自然语言或语音描述任务，应用将其转为可视化工作流（触发器、步骤、审批检查点），按日程或事件在本地运行，每步状态检查点保存到 Postgres，可断点续跑。内置 Chromium 浏览器操作无 API 的网站，提供 300+ 集成、AES-256 加密凭据库、虚拟机沙箱与本地数据存储。需自行接入 Anthropic/OpenAI/Grok 等模型账号付费使用；支持插件扩展与社区市场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/语音描述任务，自动生成可编辑的 YAML 工作流图
- 每步检查点到 Postgres，中断后从停点恢复
- 内置 Chromium 浏览器处理无 API 的网站，300+ 集成
- AES-256 加密凭据库与虚拟机沙箱隔离执行

## 适用场景

- 每周自动追踪逾期发票并发送提醒
- 每日早间汇总日历、邮件与任务简报
- 定时登录无导出功能的门户网站抓取数据更新表格
- 收件箱自动分类并起草例行回复

## 场景标签

`工作流自动化` `浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Sulla is an AI executive assistant that lives on your computer.
> L4:  Tell it what you want done in plain English. It builds the automation, runs it on schedule,
> L98: 2. **Choose your AI.** Sign in to Anthropic, OpenAI, Grok or another provider, or paste an API key.

## 星数曲线

```mermaid
xychart-beta
    title "merchantprotocol/sulla-desktop 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `087d902c1c41` · [字段定义](../../DATASET.md)*
