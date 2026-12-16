# STARDUSTLC666/dsh-email

⭐ 62 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/STARDUSTLC666/dsh-email) · [官网](https://github.com/STARDUSTLC666/dsh-suite) · 个人维护 · 中文 README

**DSH 邮件插件：多账号收发与 AI 起草审批**

DeepSeek Harness 的邮件插件，提供 IMAP/POP3/SMTP、Google/Outlook OAuth、AgentMail 多账号接入与按域名自动识别服务器。界面默认为「信桌」3 层叠卡分拣，可切换经典三栏与列表视图；本地 SQLite 通讯录支持拼音/首字母/工号补全。AI 侧通过对话助手汇总未读、起草回复并存入草稿，发送前需经 tools/pre-execute 审批核对，助手不直接发信。通过 DSH 插件面板或命令行安装，宿主版本要求 >=0.2.2-rc.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMAP/POP3/SMTP、Google/Outlook OAuth、AgentMail 多账号接入
- tools/pre-execute 发信审批闸门，AI 起草存草稿后人工核对发送
- 本地 SQLite 拼音/首字母/工号通讯录补全，数据仅存本机
- 13 套风格 × 8 套字体，默认拦截外部追踪图

## 适用场景

- 在 DSH 工作台集中收发多个邮箱账号的邮件
- 让对话助手汇总未读邮件并起草回复草稿供人工核对
- 需要定时发送与收件人禁止规则的邮件处理流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > **在 DeepSeek Harness 中安全收发多账号邮件，核对草稿后再立即或定时发送。**
> L79: 3. **AI 协同起草**：点顶栏「信使」一键查新信，或在对话中让助手汇总未读与起草回复存入「草稿」（绝不越权直接发信）。
> L89: - 需自备邮箱授权码、OAuth 客户端（Gmail 需自建 Desktop app）或 AgentMail API Key；如需代理可配账号 `proxy` 或 `HTTPS_PROXY`（见 使用说明）。

## 星数曲线

```mermaid
xychart-beta
    title "STARDUSTLC666/dsh-email 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-16"]
    y-axis "stars" 47 --> 63
    line [48, 49, 50, 51, 52, 53, 55, 56, 57, 58, 60, 62, 62]
```

2026-11-18 48 → 2026-12-16 62（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `90e6721c3bf7` · [字段定义](../../DATASET.md)*
