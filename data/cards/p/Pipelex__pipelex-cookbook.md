# Pipelex/pipelex-cookbook

⭐ 39 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Pipelex/pipelex-cookbook) · [官网](https://pipelex.com) · 组织维护

**用 MTHDS 编写、经 Pipelex 运行的 AI 方法示例集**

Pipelex 官方示例仓库：以 MTHDS 语言编写的 AI 方法案例（AI 治理问答、进度核对、社区周报、DPE 备案、报销测试、合成工单、投标评估、NDA 初审、发布稿撰写等），每个方法有地址，可在聊天机器人 MCP、编码代理插件、SDK/HTTP API、脚手架应用四种途径运行。方法跑在 Pipelex 托管 API 上，需注册账号获取 API key，README 称无需安装；另有方法库列出 v0.2.0 发布的简历分析、摘要、发票抽取、图像生成等条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个方法有地址，可经 MCP、编码代理插件、SDK/HTTP API、应用脚手架四种途径运行
- 托管 API 路径无需安装，仅需 PIPELEX_API_KEY（README 声明）
- 示例覆盖文档抽取、NDA 初审、进度核对、图像生成等方法
- 提供 Claude Code/Codex/Mistral Vibe 的插件安装命令与 /pipelex-run、/pipelex-integrate、/pipelex-scaffold 技能

## 适用场景

- 读取示例并改成自己的业务文档处理流程
- 在编码代理中通过 /pipelex-run 直接运行带地址的方法
- 用 /pipelex-integrate 把方法接入 Python/TypeScript 代码
- 为报销审核或工单路由生成合成测试数据

## 场景标签

`教程课程` `图像生成` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L4:  Worked examples of AI methods, written in MTHDS and run with Pipelex, to read, run and adapt.
> L99: ## Methods you can run by address
> L101: Each of these methods runs on the hosted Pipelex API by its address, through every door above, with nothing to ins

## 星数曲线

```mermaid
xychart-beta
    title "Pipelex/pipelex-cookbook 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 38 --> 41
    line [40, 39, 39]
```

2026-11-21 40 → 2026-12-20 39（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `76c7bba42ed0` · [字段定义](../../DATASET.md)*
