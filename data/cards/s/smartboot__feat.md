# smartboot/feat

⭐ 69 · Java · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/smartboot/feat) · [官网](https://smartboot.tech/feat/) · 组织维护 · 中文 README

**面向 Java 开发者的 Web 服务开发框架，含 AI 模块**

Feat 是一个 Java Web 服务开发框架，定位介于 Vert.x 与 Spring Boot 之间，提供 Core、Cloud、AI 三个模块：Core 基于 smart-socket（Java AIO）实现网络通信，Cloud 提供注解式 Controller、RequestMapping 与 MyBatis、YAML 配置等集成。README 给出 Maven 依赖引入方式与 Hello World 示例，并列出与 Spring Boot、Vert.x 的启动时间、内存、吞吐、延迟对比表。许可方面：Feat Core 与 Feat AI 采用 Apache 2.0，Feat Cloud 采用赞助制许可，企业使用需获得许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模块结构：Feat Core（AIO 网络通信）、Feat Cloud（注解式 Web 与持久层集成）、Feat AI
- 依赖 smart-socket 与 fastjson2 等第三方库
- 提供面向 AI 编码代理的规则文件与 llms.txt 机器可读文档入口
- Core/AI 为 Apache 2.0，Cloud 为赞助制企业许可

## 适用场景

- 用注解方式快速搭建 Java Web 服务
- 替代传统框架构建低延迟、快启动的后端服务
- 为 AI 编码代理提供框架使用规则辅助开发

## 场景标签

 · 领域:软件开发/Web 框架

## 证据(README 行号)

> L3: Somewhat like Vert.x, and somewhat like Spring Boot, Feat is a Java web service development framework.
> L43:  Feat AI
> L90: - **For AI coding agents**: Rules for Claude Code / Codex / Cursor, including the Spring habits that break Feat cod

## 星数曲线

```mermaid
xychart-beta
    title "smartboot/feat 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-15", "2026-12-20"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-21 67 → 2026-12-20 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0c5d66f1327` · [字段定义](../../DATASET.md)*
