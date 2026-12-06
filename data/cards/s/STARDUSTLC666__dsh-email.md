# STARDUSTLC666/dsh-email

⭐ 58 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/STARDUSTLC666/dsh-email) · [官网](https://github.com/STARDUSTLC666/dsh-suite) · 个人维护 · 中文 README

**DeepSeek Harness 的多账号邮件收发插件工作台**

作为 DSH 插件运行的邮件工作台：支持 IMAP/POP3/SMTP、Google/Outlook OAuth 与 AgentMail 多账号，按域名自动识别服务器（离线库/MX/SRV/Autoconfig）。界面提供「信桌」叠卡分拣、经典三栏与列表视图，含本地 SQLite 拼音通讯录、外部追踪图拦截、收件人禁止规则、立即/定时发送。AI 协同通过对话助手汇总未读与起草回复草稿，草稿须用户核对后才发送，助手不直接发信。安装依赖 DSH 宿主 >=0.2.2-rc.3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMAP/POP3/SMTP、Google/Outlook OAuth 与 AgentMail 多账号接入，按域名自动识别服务器
- 「信桌」3 层叠卡 3D 翻面视图，一键切回经典三栏
- 本地 SQLite 拼音/首字母/工号通讯录补全，数据仅存本机
- AI 起草回复草稿，经 tools/pre-execute 审批闸门核对后发送

## 适用场景

- 在 DSH 中集中管理多个邮箱账号收发邮件
- 让助手汇总未读邮件并起草回复草稿供核对
- 本地拼音补全收件人并按禁止规则控制发信

## 场景标签

 · 领域:办公/邮件工具

## 证据(README 行号)

> L5: > **在 DeepSeek Harness 中安全收发多账号邮件，核对草稿后再立即或定时发送。**
> L79: 3. **AI 协同起草**：点顶栏「信使」一键查新信，或在对话中让助手汇总未读与起草回复存入「草稿」（绝不越权直接发信）。

## 星数曲线

```mermaid
xychart-beta
    title "STARDUSTLC666/dsh-email 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 47 --> 59
    line [48, 49, 50, 51, 52, 53, 55, 56, 57, 58]
```

2026-11-18 48 → 2026-12-06 58（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `57da59ce2eb0` · [字段定义](../../DATASET.md)*
