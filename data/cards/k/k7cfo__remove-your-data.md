# k7cfo/remove-your-data

⭐ 325 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/k7cfo/remove-your-data) · [官网](https://github.com/k7cfo/remove-your-data) · 个人维护

**让 AI Agent 免费帮你向数据经纪人提交个人信息删除**

一个面向普通用户的 Agent 技能：将仓库链接粘贴进 Grok Bot、Claude Code、Codex、Cursor 等任意编程 Agent，即可自动向 people-search 网站与数据经纪人提交退出请求。核心机制包括多引擎搜索发现、自动填写退出表单、连接邮箱验证确认链接（域名核验）、10 类回复分类、法定时限跟踪与 90 天重挂监控，以及五级自动升级流程。覆盖加州 DROP（600+ 经纪人）、20 个州法律包与 GDPR/PIPEDA 等框架。本地 Python 标准库 + SQLite 运行，零依赖，无需订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Grok Bot 一键启动，或粘贴仓库链接接入 Claude Code/Codex/Cursor/ChatGPT 等 Agent
- 10 类经纪人回复自动分类，验证链接需域名匹配才点击，拒绝发送政府 ID
- 加州 DROP 一次请求覆盖 600+ 注册经纪人，含 20 个州法律包与法定时限时钟
- 本地 SQLite（chmod 600）存储，零遥测，Apache-2.0 开源，最多支持 12 位家庭成员

## 适用场景

- 从 Whitepages、Spokeo、Radaris 等 people-search 网站删除自己的个人信息
- 为不同州的家人（含未成年子女的监护人申报）批量提交退出请求
- 在经纪人重新挂出信息时通过 90 天监控自动重开工单

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: > Remove your personal information (and your entire family's) from people-search sites and data brokers automatical
> L83: The skill quietly detects whatever tools your AI host already has — browser, search, connected email, phone calling
> L63: Paste this single link into your AI and say: **"remove my data from people-search sites."**

## 星数曲线

```mermaid
xychart-beta
    title "k7cfo/remove-your-data 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 156 --> 339
    line [171, 177, 178, 185, 192, 198, 203, 208, 216, 217, 218, 291, 300, 302, 305, 308, 311, 315, 314, 319, 323, 324, 324]
```

2026-11-17 171 → 2026-12-16 324（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `cc05a5169fb8` · [字段定义](../../DATASET.md)*
