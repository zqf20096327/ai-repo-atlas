# talaria-labs/hermes-source-first

⭐ 4 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/talaria-labs/hermes-source-first) · [官网](https://hermesagent.com/marketplace/source-first) · 组织维护

**Hermes 代理插件：回答与写技能前先查权威来源，避免过时训练数据**

面向 Hermes Agent 的插件，为每个领域维护专家来源目录（厂商文档、标准、公认专家），在会话中通过提示索引、写入提醒和主题提示促使代理先查询来源再依赖自身记忆，引用所来源。代理蒸馏规则到技能时记录来源仓库、路径与 commit，`hermes source-first check` 可检测上游漂移。目录以 YAML 组织，自带 18 领域起始目录，用户可增删与 pin 版本。需安装于 Hermes 插件体系；`plugins.isolation: host` 时子命令不注册。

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

- 会话内按领域触发写入提醒（warn/block/off 三种模式）与主题提示
- 来源分 tool/doctrine/reference/reading 四类，按需查询并引用
- check 命令对比 pinned 来源与上游，报告漂移与 stale/broken 状态
- usage 命令基于本地日志统计来源咨询情况

## 适用场景

- 让代理写前端代码时优先采用浏览器平台新特性而非记忆中的旧写法
- 蒸馏厂商技能规则到自己的技能时保留来源与 commit 以便追踪变更
- 团队自定义领域来源目录，约束代理回答依据

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A Hermes Agent plugin that gives your agent the expert sources it should draw on first, domain by domain: in every
> L11: Source First is a platform, not a fixed list. It keeps a catalog of expert sources per domain (vendor guidance, sta
> L101: |Bundled skill `source-first:consult`|How to query each kind of source. Plugin skills are not listed in the skill 

## 星数曲线

```mermaid
xychart-beta
    title "talaria-labs/hermes-source-first 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a1248ee92fc0` · [字段定义](../../DATASET.md)*
