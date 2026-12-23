# henrydaum/second-brain

⭐ 704 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管的微内核 AI Agent 框架，插件化扩展能力**

一个以操作系统结构组织的自托管 AI Agent：约 10,700 行标准库 Python 的微内核内核，加上全部以插件形式实现的 agent 循环、模型后端、浏览器、终端与 Web 前端。插件可互相组合，内核通过单一调用链分发器执行安全策略（free/ask/never），插件保存即热加载。面向想自托管并定制自己 agent 的个人用户；可通过对话让 agent 编写新插件与页面。零第三方依赖，模型后端直接调用各厂商 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 微内核+插件架构，插件保存即热加载、可替换可删除
- 与 agent 共享真实 Chrome 浏览器，手机可接管同组标签页
- 安全策略按调用链判定 free/ask/never，无人值守时默认拒绝
- 零第三方依赖，后端直连各模型厂商 API，约 435 个内核测试

## 适用场景

- 自托管一个可定制的个人 AI 助手并从手机访问
- 让 agent 浏览网页、执行后台定时任务并发手机通知
- 通过对话让 agent 编写新插件扩展自身能力
- 借用其内核思路嵌入游戏、机器人或网站后端

## 场景标签

`Agent 框架` `AI 助手` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L74: - **A microkernel.** The kernel is about 10,700 lines of standard library Python. Everything else is a plugin in `b
> L90: Read on in docs/KERNEL.md (the map), docs/SDK.md (writing plugins), docs/POLICY.md (the security policy) and AGENTS

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 688 --> 705
    line [689, 690, 691, 692, 693, 692, 691, 693, 694, 695, 696, 698, 701, 704, 704]
```

2026-11-24 689 → 2026-12-23 704（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `849b0887f92b` · [字段定义](../../DATASET.md)*
