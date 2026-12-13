# k7cfo/remove-your-data

⭐ 319 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/k7cfo/remove-your-data) · [官网](https://github.com/k7cfo/remove-your-data) · 个人维护

**让 AI Agent 帮你和家人免费退出数据经纪商网站的技能**

一个面向消费级 AI Agent（Grok Bot、Claude Code、Codex、Cursor 等）的技能：将仓库链接粘贴给 AI 后，由其驱动一个零依赖的 Python stdlib + SQLite 引擎，在人物搜索与数据经纪商网站上执行个人信息退出流程。覆盖加州 DROP（600+ 经纪商）、20 个州法律包及 GDPR/UK GDPR/PIPEDA/APP 时限追踪，含 10 类回复分类、验证链接域名核验、90 天重新上架监控，最多支持 12 名家庭成员。本地运行、无遥测，部分步骤（CAPTCHA、电话核验）需人工配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎发现与自动提交第一方退出表单
- 10 类经纪商回复分类与验证链接域名核验
- 加州 DROP 一请求覆盖 600+ 经纪商，20 州法律包法定时限追踪
- 本地 SQLite chmod 600 存储，零遥测，Apache-2.0 开源

## 适用场景

- 把个人信息从 Spokeo、Whitepages 等人物搜索网站移除
- 一次性为最多 12 名家人朋友执行退出流程
- 跟踪法定处理时限并自动起草催办与投诉文件
- 监控经纪商重新上架并在确认消失后观察 90 天

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: > Remove your personal information (and your entire family's) from people-search sites and data brokers automatical
> L45: - **Under the hood:** A full tour of the **9,388-line zero-dependency Python stdlib + SQLite engine**, **741 passin
> L83: The skill quietly detects whatever tools your AI host already has — browser, search, connected email, phone calling

## 星数曲线

```mermaid
xychart-beta
    title "k7cfo/remove-your-data 星数(近 22 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 121 --> 337
    line [139, 152, 171, 177, 178, 185, 192, 198, 203, 208, 216, 217, 218, 291, 300, 302, 305, 308, 311, 315, 314, 319]
```

2026-11-14 139 → 2026-12-13 319（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bcfe85602bc0` · [字段定义](../../DATASET.md)*
