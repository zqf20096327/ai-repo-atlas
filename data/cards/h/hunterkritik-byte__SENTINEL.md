# hunterkritik-byte/SENTINEL

⭐ 3 · Go · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/hunterkritik-byte/SENTINEL) · 个人维护

**AI 辅助安全评估平台：供授权企业安全团队管理漏洞发现与披露**

面向产品/应用安全团队与持授权研究者的 AI 辅助安全研究平台，覆盖资产登记、代码与配置分析、发现管理、证据链与人工审批披露。技术栈为 Go API/CLI + PostgreSQL + React/Next.js 仪表盘 + Expo 移动端工作区，含多供应商 AI 网关、结构化输出校验、token 预算与 SHA-256 审计链。当前为早期本地原型，仅适合本地开发与受控演示，非生产级扫描器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Provider 中立 AI 网关：OpenAI、Anthropic、Google、Groq、OpenRouter 与自定义 OpenAI 兼容端点
- 审批门控的证据上传与人工审阅披露状态机（无外发）
- SHA-256 链式审计记录与验证端点
- 只读 TypeScript MCP 服务器，固定 API 白名单

## 适用场景

- 授权范围内的企业安全评估项目与发现管理
- AI 辅助证据审查与报告起草，人工审批后披露
- 本地受控环境中运行多组件安全工作流原型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: SENTINEL is an AI-assisted security research platform being developed for authorized enterprise security assessments
> L38: - Provider-neutral Go AI interface supporting OpenAI, Anthropic Claude, Google, Groq, OpenRouter, and custom OpenAI
> L8: > **Status: Early development / controlled local prototype.** The repository includes PostgreSQL-backed project, ass

## 星数曲线

```mermaid
xychart-beta
    title "hunterkritik-byte/SENTINEL 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e47cad91bafb` · [字段定义](../../DATASET.md)*
