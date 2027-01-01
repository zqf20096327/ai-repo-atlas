# visual-req/visual-spec

⭐ 52 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/visual-req/visual-spec) · 组织维护 · 中文 README

**把一句话需求变成可审规格、原型、代码与测试的 AI 编辑器技能**

以 Skill 形式安装到支持斜杠命令的 AI 编辑器（Trae/Claude Code/Cursor/GitHub Copilot 等），通过 10 个 /vspec:* 命令分阶段产出：需求背景与流程、功能清单、逐函数详设（RBAC/校验/交互）、数据模型与可运行原型、验收/单元/集成测试及 Playwright 脚本。附离线确定性 CLI 工具链 vspec，提供 12 条规则的质量门禁（含 S-009/S-010 安全规则不可豁免），输出仅写入本地项目目录，无遥测，不额外申请 API key（复用编辑器已配置模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 /vspec:* 斜杠命令覆盖需求→详设→验证→测试→规划全流程
- 离线 vspec CLI：12 条确定性校验规则，支持 SARIF/JSON 等 CI 输出
- 无额外 API key，直接使用编辑器已配置的模型
- 产物为纯 Markdown+JSON，可导出追溯矩阵并交给 OpenSpec/BMAD 工作流

## 适用场景

- 把模糊的业务想法转成可评审的场景、原型与验收用例
- 工程师获得含权限/校验/逻辑的实现级规格与数据模型
- QA 将关键场景转成可执行验收用例与 Playwright 脚本
- 在 CI/pre-commit 中对规格与测试做确定性质量门禁

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: Prerequisites: Node.js ≥ 18 and a Skill-enabled AI editor (supported editors).
> L27: 2. Run `/vspec:new lang=en` and paste your requirement (example below). It asks clarifying questions — answer them 
> L89: |⑤ Acceptance & testing|`/vspec:test`|Acceptance cases, unit/integration cases, Playwright scripts or automated tes

## 星数曲线

```mermaid
xychart-beta
    title "visual-req/visual-spec 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-03 52 → 2027-01-01 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1da7603de5b7` · [字段定义](../../DATASET.md)*
