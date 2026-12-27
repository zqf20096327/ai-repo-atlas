# smilemin07/korean-rnd-regs-mcp

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/smilemin07/korean-rnd-regs-mcp) · [官网](https://pypi.org/project/korean-rnd-regs-mcp/) · 个人维护

**面向韩国 R&D 从业者的法规检索 MCP 服务器：AI 辅助法规检索与审查**

韩国国家研发（政府 R&D）法规审查用 MCP 服务器，收录 66 部法律、施行令、施行规则与行政规则（含国家研发创新法及各部委 R&D 规定）。通过 7 个 MCP 工具提供关键词检索、条文定位与规定清单查询，法规原文经国家法令信息中心 OpenAPI 实时获取，用户需自行申请 API Key。提供远程 MCP 地址，支持接入 Claude Web、Claude Code、ChatGPT Web 与 Codex；README 提示审查结果随所用模型而异，并建议启用 Work 模式下的特定 effort 级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 7 个 MCP 工具（health、list_rule_sets、search_provision 等）
- 法规原文经国家法令信息中心 OpenAPI 自动调取
- 支持 Claude Web/Claude Code/ChatGPT Web/Codex 四种接入方式
- 覆盖 66 部法规：创新法体系、各部委 R&D 规定与核心行政规则

## 适用场景

- 审查科研经费、薪酬等具体场景适用的法规条文
- 比较不同部委或相似规定的差异
- 为 R&D 课题变更等行政流程确认所需法规依据

## 场景标签

 · 领域:法律科技/政务信息检索

## 证据(README 行号)

> L7: 연구행정 규정 검토용 MCP server. AI를 활용하여 아래와 같은 정보를 얻을 수 있습니다.
> L90: ### 2단계: 사용하는 AI에 연결하기
> L335: **7개 MCP tool**:

## 星数曲线

```mermaid
xychart-beta
    title "smilemin07/korean-rnd-regs-mcp 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-28 15 → 2026-12-27 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `9dbd29060141` · [字段定义](../../DATASET.md)*
