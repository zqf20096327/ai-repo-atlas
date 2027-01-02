# Abdelrhman-Ellithy/Ellithium

⭐ 41 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Abdelrhman-Ellithy/Ellithium) · [官网](https://abdelrhman-ellithy.github.io/ellithium.github.io/) · 个人维护

**AI 加持的 Java 测试自动化框架：Web/移动/API/数据库测试**

面向 SDET 的 Java 测试自动化框架，在 Selenium、Appium 和 Rest Assured 之上封装等待、重试、报告、截图、录像与自愈定位器，支持 TestNG 与 Cucumber。AI 相关机制包括：内嵌于 JAR 的本地小模型对失效定位器做自愈排序（数据不出本机）、可选默认关闭的语言模型修复步骤，以及向 Claude Code/Copilot/Codex 等 AI 编码代理分发的技能指南。通过 Maven Central 依赖引入，需 JDK 25 与 Maven 3.9.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自愈定位器三步修复：指纹比对、内嵌本地模型、可选语言模型
- 自带技能包分发到 .claude/.agents 目录供 AI 编码代理读取
- 浏览器会话录制并生成测试或 Page Object
- 覆盖 9 种数据库与 Allure 报告、Slack/邮件通知

## 适用场景

- 为 Web、移动、API 与数据库测试搭建统一自动化框架
- 页面定位器变更后自动修复并输出修复报告供人工确认
- 让 AI 编码代理按框架规则编写测试代码

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Ellithium is a Java framework for automated web, mobile, API and database tests. It puts waiting, retries, reports,
> L87: 2. **Local model:** ranks similar elements with a small model inside the JAR. Nothing leaves your machine.
> L110: Ellithium brings its own skill, a short guide that teaches an AI coding agent the real classes, rules and settings

## 星数曲线

```mermaid
xychart-beta
    title "Abdelrhman-Ellithy/Ellithium 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 42
    line [36, 37, 38, 41, 41]
```

2026-12-04 36 → 2027-01-02 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6825c961246b` · [字段定义](../../DATASET.md)*
