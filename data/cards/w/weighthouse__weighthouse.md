# weighthouse/weighthouse

⭐ 28 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/weighthouse/weighthouse) · [官网](https://weighthouse.ai/) · 个人维护

**自托管 Hugging Face/ModelScope 模型库与下载管理器**

面向拥有 GPU 机器与 NAS 的用户：搜索 Hugging Face 与 ModelScope 模型、固定 revision、按文件下载到自控存储，跟踪上游变更并可审阅 diff 决定更新。模型以普通文件存放，可停止容器后将推理引擎指向目录。支持扫描既有模型目录建立索引、多存储位置间移动模型，通过 MCP 键与角色权限向人员和 agent 提供受控访问，附带审计日志。以 Docker 容器分发，单机模式使用 SQLite，本产品自身不需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管模型库：搜索、pin revision、按文件下载到自控存储并跟踪上游变更
- MCP 客户端与命名键的受控访问（权限范围、agent key 历史与可选审计日志）
- 十项内置 agent skills，覆盖研究、库审查与日常运维
- Weighthouse Hub 以 Hugging Face/ModelScope 兼容路由对外提供模型（默认关闭）

## 适用场景

- 在 NAS 和多台 GPU 机器间统一管理下载的模型权重
- 让 agent 检查库内模型、对比上游并规划下载
- 实验室团队共享模型、笔记和自己上传的微调

## 场景标签

 · 领域:LLM 基础设施/模型资产管理

## 证据(README 行号)

> L5:  A self-hosted model library and download manager for Hugging Face and ModelScope.
> L25: Give an MCP client a named key with just `search` and `read`. It can compare what's in your library with what's ava
> L43: Weighthouse manages the library. Your workloads pull from it when they're ready. Do you want a download to decide w

## 星数曲线

```mermaid
xychart-beta
    title "weighthouse/weighthouse 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-27", "2026-12-30"]
    y-axis "stars" 5 --> 30
    line [7, 10, 22, 25, 26, 27, 28, 28]
```

2026-11-02 7 → 2026-12-30 28（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8459def0c39e` · [字段定义](../../DATASET.md)*
