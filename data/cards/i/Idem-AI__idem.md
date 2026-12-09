# Idem-AI/idem

⭐ 73 · TypeScript · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/Idem-AI/idem) · [官网](https://idem.africa) · 组织维护

**泛非 AI 平台：从创意描述生成品牌、商业计划与应用并部署**

IDEM 是一个单体仓库（monorepo），包含多个应用：API 负责认证、项目、AI 生成、PDF、计费与支付（Express/MongoDB/Redis/MinIO）；Console、Landing、Simulator、AppGen、iDeploy 前后端分别承担登录态应用、双语公共站点、商业压力测试、浏览器内应用生成与部署平台。用户输入一段想法描述后，系统产出品牌识别、商业计划与财务模型、路演稿、法律文档、传播材料、Web 应用，并部署到非洲的服务器。本地开发基于 npm workspaces、Node 24 与 Docker Compose 启动的 mongodb/redis/minio/postgres 等服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从想法描述生成品牌、商业计划、法律文档与路演稿
- AppGen 在浏览器内运行应用生成
- Simulator 对商业方案做压力测试与情景模拟
- iDeploy 提供部署平台前后端

## 适用场景

- 输入创业想法一键生成完整的商业资料包
- 对商业模型做情景压力测试
- 在非洲服务器上部署生成的 Web 应用

## 场景标签

`AI 助手` `AI 写作` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: IDEM is a sovereign pan-African AI platform. From a short description of an idea, it produces a brand identity, a bu
> L15: |API|`apps/api`|Express, TypeScript, MongoDB, Redis, MinIO|Authentication, projects, AI generation, PDFs, billing a

## 星数曲线

```mermaid
xychart-beta
    title "Idem-AI/idem 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09"]
    y-axis "stars" 61 --> 74
    line [62, 63, 64, 70, 72, 73, 73]
```

2026-11-10 62 → 2026-12-09 73（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `17580e282102` · [字段定义](../../DATASET.md)*
