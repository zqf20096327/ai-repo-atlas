# ajaybe-ops/unbin

⭐ 3 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ajaybe-ops/unbin) · 个人维护

**面向家庭的分步安全维修诊断 agent 应用**

基于 Next.js 的自托管维修诊断应用：用户描述故障并可附标签照片，模型按「评估→安全→下一步→需要什么→来源」的固定结构逐节点输出诊断，每步带危险项检查与 STOP 条件，按技能等级和工具清单校准步骤。支持 demo 模式在无 API key 时运行规则式分诊；照片在浏览器压缩后仅发送到用户自己的模型端点，不持久化；可一键导出 markdown 维修单。服务器无状态、无数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐步分步诊断：每次一个节点，带通过/失败分支与 STOP 安全门
- 照片诊断：浏览器内降采样至 1280px，仅发送到用户模型端点
- 无 key 的 demo 模式，规则式分诊可完整体验界面
- 一键导出 markdown 案例文件，可交给零件商或技师

## 适用场景

- 家电出故障时按安全步骤排查是哪一环坏了
- 没有工具的新手获得与自身技能匹配的检查步骤
- 自托管一个不带厂商 SDK 的维修诊断助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: A safety-first repair agent for household things. You describe the fault, add a photo of the
> L31: So the app enforces a shape on every answer: _Assessment → Safety → Next step → What I need from
> L80: Any OpenAI-compatible `/chat/completions` endpoint works — there is no vendor SDK in the

## 星数曲线

```mermaid
xychart-beta
    title "ajaybe-ops/unbin 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a58eb22a749f` · [字段定义](../../DATASET.md)*
