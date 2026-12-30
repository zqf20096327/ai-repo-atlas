# Kohaku-Lab/KohakuTerrarium

⭐ 584 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**面向开发者的多智能体团队框架：creature/terrarium 组织协作**

KohakuTerrarium (KT) 是构建 AI 智能体团队的框架，内置思考、工具使用、相互通信与断点续跑机制，用户只需编写差异化部分。核心概念为 creature（单个智能体）、terrarium（智能体团队图）与 laboratory（承载它们的计算机群），底层是支持 Python/TypeScript/Rust/C 的 Karyo 内核。智能体可在无窗口守护下长期运行，会话以文件形式保存可跨重启续跑，支持定时/消息唤醒，并提供桌面应用、终端、浏览器、VS Code、MCP 与 HTTP/WebSocket 等多种接入方式。基于修改版 Apache-2.0 许可，要求衍生作品保留名称来源标识。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- creature/terrarium/laboratory 三层组织模型与运行时可变的团队图
- 会话以文件保存，重启后续跑；定时器/计划/频道消息可唤醒智能体
- 内置文件、shell、notebook、web、图片视频工具与子智能体，支持 100+ 模型
- kt link 可将 Claude Code、Codex、agy 接入团队，兼容 MCP 服务器工具

## 适用场景

- 让一组智能体自主协作完成长时任务并跨天续跑
- 把智能体部署到多台计算机分布式执行文件与命令操作
- 通过 Discord/Telegram/QQ 在手机上与常驻智能体交互
- 将智能体嵌入自己的 FastAPI 服务或程序

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: KohakuTerrarium (KT) is a framework for teams of AI agents. How they think, use tools, talk to each other and pick 
> L53: Under all of it is Karyo: the loop of an agent as a library, for Python, TypeScript, Rust and C. KT has decided the

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 554 --> 586
    line [556, 557, 558, 559, 560, 561, 562, 563, 565, 566, 567, 568, 572, 573, 584]
```

2026-12-01 556 → 2026-12-30 584（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `608a13b0622b` · [字段定义](../../DATASET.md)*
