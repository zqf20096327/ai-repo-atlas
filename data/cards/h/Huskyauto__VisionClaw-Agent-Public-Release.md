# Huskyauto/VisionClaw-Agent-Public-Release

⭐ 26 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Huskyauto/VisionClaw-Agent-Public-Release) · [官网](https://agenticcorporation.net) · 个人维护

**自托管多租户 AI agent 工作台，自带角色、工具与技能清单**

自托管、BYO-keys 的多租户 AI agent 工作区：描述中列出 18 个 persona、429 个工具、68 个技能、104 个模型接入及多类平台索引。README 以版本化更新日志形式记录路由与降级（含 failover 与免费模型轮换）、零数据留存决策、重复运行评估（Pass@k / Pass^k 与分歧点报告）、权限回归测试、沙箱化 HTML 预览、Drive 授权边界、账单审查工作台与 Demo Studio 等。仓库明确声明导出的是净化源码快照，不含运行时部署或平台认证。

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

- 多租户 agent 工作区：18 personas、429 tools、68 skills（README 描述声明）
- 模型路由与 failover：429/401 时切换备用路由，含免费模型轮换与 kill switch
- 重复运行评估器记录工具调用序列并报告首个分歧点
- 沙箱化 HTML 预览与离线导出，源码快照排除凭证与私有记录

## 适用场景

- 自托管搭建多租户 agent 工作台并自带密钥接入
- 对 agent 运行做权限回归与重复运行一致性评估
- 在沙箱中预览并导出生成的 HTML 应用

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36:  `server/lib/free-model-rotation.ts`), Cloudflare Clef 2 zero-data-retention
> L41:  stop-and-ask permission-regression battery (`server/lib/permission-regression.ts`).
> L57:  credentials, runtime state or proprietary material. A source push is not an

## 星数曲线

```mermaid
xychart-beta
    title "Huskyauto/VisionClaw-Agent-Public-Release 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `445dc84fa79d` · [字段定义](../../DATASET.md)*
