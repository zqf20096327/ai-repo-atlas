# smartboot/feat

⭐ 69 · Java · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/smartboot/feat) · [官网](https://smartboot.tech/feat/) · 组织维护 · 中文 README

**面向 Java Web 开发者的服务开发框架，含 AI 模块**

Feat 是一个 Java Web 服务开发框架，定位类似 Vert.x 与 Spring Boot，核心模块基于 smart-socket（Java AIO 网络通信）与 fastjson2 构建，支持注解式 Controller 与响应式/异步风格的服务开发。框架分为 Feat Core、Feat Cloud、Feat AI 三个模块，Feat Cloud 额外依赖 mybatis 与 snakeyaml。README 提供基于 Maven 依赖的快速上手示例，给出与 Spring Boot、Vert.x 的启动时间、内存、吞吐、延迟对比表，并为 AI 编码代理提供 Claude Code/Codex/Cursor 规则文件与 llms.txt 机器可读文档入口。许可上，Core 与 AI 采用 Apache 2.0，Cloud 采用赞助授权模式。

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

- 基于 smart-socket（Java AIO）的异步 Web 服务框架，分 Core/Cloud/AI 三模块
- 提供 Claude Code / Codex / Cursor 规则文件与 llms.txt 机器可读文档入口
- 注解式 Controller 快速上手（Feat Cloud + Maven 依赖）
- README 附与 Spring Boot、Vert.x 的性能指标对比表

## 适用场景

- 用注解方式快速搭建 Java Web 服务
- 在异步/响应式风格下开发后端接口
- 为 AI 编码代理配置项目规则以生成符合框架约定的代码

## 场景标签

 · 领域:软件开发框架/Java Web

## 证据(README 行号)

> L3: Somewhat like Vert.x, and somewhat like Spring Boot, Feat is a Java web service development framework.
> L43:  Feat AI
> L90: - **For AI coding agents**: Rules for Claude Code / Codex / Cursor, including the Spring habits that break Feat cod

## 星数曲线

```mermaid
xychart-beta
    title "smartboot/feat 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-15", "2026-12-19"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-20 67 → 2026-12-19 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e56449b1e7a1` · [字段定义](../../DATASET.md)*
