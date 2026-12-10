# Abdelrhman-Ellithy/Ellithium

⭐ 38 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Abdelrhman-Ellithy/Ellithium) · [官网](https://abdelrhman-ellithy.github.io/ellithium.github.io/) · 个人维护

**AI 加持的 Java 统一测试自动化框架：Web/移动/API/数据库测试**

基于 Maven 的 Java 测试自动化框架，整合 TestNG、Cucumber、Rest Assured、Selenium、Appium，覆盖 Web、移动、API 及 SQL/NoSQL 数据库测试，支持 BDD、跨浏览器、并行执行、无头模式与 Allure 报告。AI 部分包括三级 Self-Healing 定位器恢复（算法启发式→内置本地模型→LLM）、Codegen 录制生成代码、自然语言会话内扩展测试步骤、手工用例转自动化脚本，LLM 通过 ai-config.properties 配置。要求 JDK 25 与 Maven 3.9.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级 Self-Healing 级联：算法启发式（离线）→设备端本地模型→LLM 生成替代定位器
- Codegen 录制器将浏览器操作生成为 TestNG 类或 Page Object，支持 iframe 与 Shadow DOM
- 手工测试用例（JSON/文本）一键转换为 Page Object、TestNG 测试与 BDD feature 文件
- 支持 BrowserStack、LambdaTest、Sauce Labs 云设备实验室与 Jenkins/GitHub Actions/GitLab CI 集成

## 适用场景

- 为 Web 与移动应用搭建统一的自动化测试工程
- 测试脚本中定位器失效时自动修复
- 将已有手工测试用例批量转为自动化脚本与 BDD 文件
- 对 REST API 与多种 SQL/NoSQL 数据库做后端测试

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Ellithium** is a Unified powerful, flexible, and scalable test automation framework designed to streamline and en
> L54: |AI Self-Healing|Codegen Recorder|LLM Test Generation|Live In-Session Test Extension|Manual Test → Script|BDD Featu
> L72: ### 🤖 AI-Powered Features

## 星数曲线

```mermaid
xychart-beta
    title "Abdelrhman-Ellithy/Ellithium 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 32 --> 39
    line [33, 36, 37, 38, 38]
```

2026-11-11 33 → 2026-12-10 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `189bb912754e` · [字段定义](../../DATASET.md)*
