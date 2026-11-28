# ESIPFed/Geoweaver

⭐ 95 · JavaScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ESIPFed/Geoweaver) · [官网](https://geoweaver.dev) · 组织维护

**科研人员的脚本工作流管理器：记录、复跑与分享数据流水线**

把散落的 Python/shell 脚本和 Jupyter notebook 组织成可在本机、SSH 服务器与 HPC 集群上运行的工作流：浏览器画布连接步骤，每次运行留存代码、日志、状态与耗时，支持版本对比、检查点恢复和 zip 导出导入。单 Java 程序内置 H2 数据库（可选 MySQL/PostgreSQL），提供 CLI 与 JSON 命令行。源自地球科学 AI 工作流场景，3.x 起提供 Agent API 供 AI 编码代理安全调用，Agent API 默认仅监听本机、通过 SSH+令牌鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 步骤用现有 Python/shell/notebook，无需改写或学工作流语言
- 每次运行留存代码、完整日志与状态，支持检查点恢复
- 可在本机、SSH 服务器、HPC 节点、Jupyter 服务器、Google Earth Engine 上执行
- Agent API（JSON HTTP）供 Claude Code/Codex/Cursor 等代理构建与运行工作流

## 适用场景

- 把多台服务器上的科研脚本整理成可复跑的工作流
- 数月后回溯某次结果用的是哪份代码与日志
- 让 AI 编码代理代为编写并运行科学计算流程，事后在浏览器审查

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Geoweaver turns the scripts behind your research into workflows you can run, rerun and share, on your laptop, on 
> L77: |**Agent API**|A JSON HTTP API for AI coding agents, answering only this computer by default (Agent API).|
> L98: Geoweaver gives an AI coding agent (Claude Code, Codex, Cursor) a safe, reproducible place to run science code: the

## 星数曲线

```mermaid
xychart-beta
    title "ESIPFed/Geoweaver 星数(近 2 点)"
    x-axis ["2026-10-26", "2026-11-28"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-10-26 95 → 2026-11-28 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d4b4a68425c6` · [字段定义](../../DATASET.md)*
