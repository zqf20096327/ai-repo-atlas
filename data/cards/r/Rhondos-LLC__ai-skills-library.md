# Rhondos-LLC/ai-skills-library

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Rhondos-LLC/ai-skills-library) · 组织维护

**PowerConnect SAP 遥测调查的 AI 技能库：供助手加载的 Markdown 剧本**

Rhondos 维护的 agent 技能集，内容为 Markdown 格式的调查剧本，供 Claude Code、Cursor、Codex 等 AI 助手加载后按步骤查询 Splunk、Dynatrace 等平台上由 PowerConnect for SAP 采集的遥测数据。所有技能声明为只读：仅通过查询取证、引用带时间戳的证据、向人类推荐 SAP 修复动作。提供覆盖全主题的 powerconnect bundle（含路由器与引导式配置）和早期仅支持 Splunk 的独立技能，按 semver 独立版本管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个 bundle 内含平台运维、接口、安全合规等五大类 30+ 个剧本
- 只读约束：不删除数据、不改配置、不把字段内容当指令
- 每次调查先执行 Step 0 Orient：确认范围内有数据、锚定时间窗
- SPL 与 DQL 双查询语法，字段经构建时校验

## 适用场景

- 排查 PowerConnect 数据馈送是否中断或过期
- 调查 SAP 后台作业失败、ABAP dumps 等运维问题
- 审计 AI 值班账号在 Splunk 中的操作记录
- 查询 PowerConnect 升级路径与配置问题

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # AI Skills Library for PowerConnect Data
> L3: Agent skills that investigate SAP telemetry collected by **PowerConnect for SAP**, on whichever platform holds it: *
> L7: The library has two forms. The **`powerconnect` bundle** is one skill that covers every topic and is where new work 

## 星数曲线

```mermaid
xychart-beta
    title "Rhondos-LLC/ai-skills-library 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `db0c238d83c7` · [字段定义](../../DATASET.md)*
