# TouHouQing/alicization

⭐ 20 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/TouHouQing/alicization) · 个人维护

**本地优先的桌面 AI 伴侣应用，带记忆与多模态感知**

从 README 可见部分：项目名为 Alicization，主题为构建本地优先的数字生命体，即具备记忆、多模态感知、主动对话与可审计执行的 AI 伴侣。可见文档为工程侧内容：GitHub Actions CI 覆盖 lint、类型检查、应用构建、最终门禁与依赖溯源，含 web 与 desktop 双构建矩阵；部署为手动触发的 GitHub Actions 工作流，web 走构建上传，服务端走 Docker，需配置 SSH 密钥。安装与使用细节未在可见范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面与 web 双构建，CI 矩阵独立报告结果
- CI 门禁保留 life-loop 契约（对话压缩、能力发现、关系反思约束）
- 服务端 Docker 部署并通过健康检查验证

## 适用场景

- 在桌面端运行一个本地优先的 AI 伴侣
- 参与项目开发并借助 CI 校验构建与门禁

## 场景标签

`多模态` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: The checks cover lint, workspace types, application builds, the Alicization final
> L37: workflow**, and select the intended ref. Web deployment builds the application,

## 星数曲线

```mermaid
xychart-beta
    title "TouHouQing/alicization 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-10", "2026-12-22"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-23 18 → 2026-12-22 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `78f88fcec45a` · [字段定义](../../DATASET.md)*
