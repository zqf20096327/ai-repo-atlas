# ashish7802/awesome-api-skills

⭐ 14 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ashish7802/awesome-api-skills) · [官网](https://awesome-api-skills-6y6z.vercel.app) · 个人维护

**为 AI 编码 agent 提供 141 个 API 集成技能规范的知识库**

仓库收录 141 个经 JSON Schema 校验的 API `SKILL.md` 规范与 555 个 UI/UX 前端技能，覆盖支付、认证、数据库、消息、云服务等类别，配套 323 边知识图谱与 @awesome-api-skills/validator 校验器。每条技能声明 verificationTier（官方维护/沙箱实测/文档核对等 6 级），README 说明全部 141 条为社区编写、official 标记均为 false。使用方式为浅克隆后直接复制到项目的 .claude/skills/ 并在提示中引用，或通过 npm 构建的 CLI 与 Web 应用浏览。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个 schema 校验的 API SKILL.md 与 555 个 UI/UX 技能，附验证分级元数据
- 323 边知识图谱与倒排索引搜索、CLI 与交互式 Web 应用
- npm run benchmark 提供本地可复现的解析/搜索/校验基准
- 225 项 Vitest 测试覆盖 CLI 安全、契约/HMAC 离线测试等

## 适用场景

- 让 Claude Code/Cursor 等 agent 依据 SKILL.md 生成正确的 API 集成代码
- 查阅某 API 的常见 AI 生成误区与生产检查清单
- 为编写新的 API 技能贡献提供校验与图谱构建工具链

## 场景标签

`精选清单` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### Structured, strictly schema-validated `SKILL.md` context specifications for AI coding agents — covering **141 AP
> L29: `awesome-api-skills` provides **141 strictly schema-validated API `SKILL.md` specifications** (`skills/`) and **555

## 星数曲线

```mermaid
xychart-beta
    title "ashish7802/awesome-api-skills 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `11dfda4c57a1` · [字段定义](../../DATASET.md)*
