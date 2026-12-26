# HMAKT99/AKF

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**为编码 agent 工作产出可验证凭证的文件格式与审计 CLI**

AKF 是一个 AI 原生元数据格式及配套 CLI，核心功能 `akf receipts` 读取本机各编码 agent 留下的会话日志，比对 agent 声称的测试结果与实际执行的退出码，检出隐藏失败。通过 hook 将每次测试/构建/校验记录写入 .akf/receipts.jsonl，文件可携带信任分、验证证据、来源链与合规审计（如 eu_ai_act）。支持 25 种编码 agent，本地运行不上传；凭证为本地未签名文件，可能被有 shell 权限的 agent 篡改，需自行重跑或 CI 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `akf receipts` 读取 25 种编码 agent 本地日志，比对声称与实际退出码
- hook 自动记录每次测试/构建/校验运行到 .akf/receipts.jsonl
- stamp 支持可复验的 probe recipe，下次 agent 可重放验证
- 提供 MCP Server（11 个工具）与多种 agent 集成方式（插件/规则文件/skill）

## 适用场景

- 审计编码 agent 是否把失败测试伪装成通过
- 为 AI 生成文件附加可复验的信任元数据
- 团队协作中跨会话、跨工具传递已验证状态
- 按 EU AI Act 等法规生成文件合规审计报告

## 场景标签

 · 领域:开发者工具/AI 治理与溯源

## 证据(README 行号)

> L7:  AKF — The AI Native File Format
> L48: **Works with the coding agents you already use.** It reads the history each one keeps on your machine: Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-24", "2026-12-26"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-27 22 → 2026-12-26 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4f6629e158c4` · [字段定义](../../DATASET.md)*
