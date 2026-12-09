# andrearaponi/walden

⭐ 65 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/andrearaponi/walden) · [官网](https://andrearaponi.github.io/walden/) · 个人维护

**给开发团队提供规格驱动开发与发布门禁的 Go CLI**

Walden 是一个确定性 Go CLI，将功能从意图推进到认证发布：需求以 EARS 验收标准编写并带稳定 ID，设计覆盖每条标准，每个叶子任务附可执行验证证明；完成任务后记录绑定规格链与代码的证据，文档或代码变更会触发过期提示，`walden release check` 作为 CI 发布门禁。多数团队经编码代理使用：AI 技能负责提问、起草需求、设计架构，CLI 强制阶段顺序与证据新鲜度，人工审批不可代行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段门禁流程：Requirements→Design→Tasks→Execute，逐阶段审批
- EARS 验收标准 + 100% 覆盖的可追溯性与可执行验证证明
- 变更后过期检测与 `walden release check` 发布门禁，严格模式绑定提交
- 纯 Go 标准库实现，零外部依赖，提供 AI 技能供编码代理驱动

## 适用场景

- 在 CI 中对声明范围做发布前门禁检查
- 用编码代理起草 EARS 需求并逐任务执行验证证明
- 长期仓库中对既有规格做棕地采纳与契约整合

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: Most teams run Walden through a coding agent. The AI skill handles the non-deterministic half — asking clarifying q
> L173: Prefer to drive the CLI directly? The Quickstart walks one real feature from `walden repo init` to a releasable ve

## 星数曲线

```mermaid
xychart-beta
    title "andrearaponi/walden 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-27", "2026-12-06", "2026-12-09"]
    y-axis "stars" 58 --> 66
    line [59, 60, 61, 62, 63, 65, 65]
```

2026-11-10 59 → 2026-12-09 65（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `69b1591e4526` · [字段定义](../../DATASET.md)*
