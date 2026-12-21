# cymoo/lovia

⭐ 20 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/cymoo/lovia) · [官网](https://cymoo.github.io/lovia) · 个人维护 · 中文 README

**Python agent 框架：可作库导入、开箱本地助手或自建基座**

lovia 是一个 Python agent 框架，提供同一 agent 循环的三种使用方式：作为库导入（工具、流式、会话、审批、上下文管理）、运行 `lovia web` 得到在项目文件夹内读写文件、执行命令、记忆与 MCP 的本地助手，或用 `default_app()`/`create_app()` 搭建自己的助手应用。核心仅依赖 httpx、pydantic、pyyaml，其余为可选扩展；支持多 agent 子任务、检查点恢复、上下文压缩、插件（Skills/MCP/Memory）与离线测试。需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 agent 循环三种用法：库、现成本地助手、自建基座
- 核心仅 3 个硬依赖，MCP/web/PDF 为可选 extras
- 敏感工具审批、会话检查点崩溃恢复、上下文压缩保留 prompt cache
- create_app 返回 FastAPI 应用，可仅暴露 JSON+SSE API

## 适用场景

- 在 Python 项目中以库方式构建带工具调用的 agent
- 本地运行一个能编辑文件、执行命令的项目助手
- 基于同一套组件定制带品牌页面的 agent 产品

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: **One agent loop, three ways to use it.** lovia is a Python agent framework you
> L15: `httpx`, `pydantic` and `pyyaml`; everything else is opt-in.
> L20: |**A ready-made harness**|A local assistant that works in your project folders, with files, shell, memory, skills a

## 星数曲线

```mermaid
xychart-beta
    title "cymoo/lovia 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-03", "2026-12-21"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-22 18 → 2026-12-21 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7a97a8825906` · [字段定义](../../DATASET.md)*
