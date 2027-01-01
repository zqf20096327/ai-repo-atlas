# isheng-eqi/dsh-hermes-memory

⭐ 26 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/isheng-eqi/dsh-hermes-memory) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供双库持久记忆的 DSH 插件**

将 hermes-agent 的记忆机制移植为 DeepSeek Harness（DSH）插件：以 MEMORY.md/USER.md 式双库（user 1375、memory 2200 字符预算）保存用户偏好与环境事实，主模型通过 memory 工具做原子策展，注入采用首次读取的冻结快照；另提供可选的独立后台复盘，默认每 10 个用户回合触发，最多 16 次模型请求，修改/删除旧条目需用户在面板待审批准。默认静态 bundle 形式安装，依赖 DSH 的 tools/timer/sessionProjections 与 JSON 存储后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双库有界记忆：user 与 memory 库按 Unicode 码点计预算，超限不自动截断
- 模型可见 memory 工具支持 add/patch/remove 批次原子落盘
- 后台复盘独立配置 provider/model，支持确认开关、请求上限与超时预算
- 面板提供行版本令牌防 ABA 冲突、导出备份与历史压缩

## 适用场景

- 让 DSH 中的 agent 跨会话记住长期偏好与项目环境约定
- 需要人工审核 AI 修改长期记忆的团队
- 为付费模型控制复盘用量的 DSH 用户配置独立低成本复盘模型

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 将 Hermes 内置记忆 的双库、冻结快照、原子策展与周期后台复盘适配到 DeepSeek Harness。
> L26: 插件需要 `tools`、`timer`、`sessionProjections` 及 JSON storage backend。Web profile 已带存储组件，不应重复声明它们。缺少存储时返回错误，不会把旧数据当空库覆盖。

## 星数曲线

```mermaid
xychart-beta
    title "isheng-eqi/dsh-hermes-memory 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 27
    line [22, 23, 22, 23, 24, 26, 26]
```

2026-12-02 22 → 2027-01-01 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `f46f9372e136` · [字段定义](../../DATASET.md)*
