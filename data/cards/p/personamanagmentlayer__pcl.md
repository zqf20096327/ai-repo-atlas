# personamanagmentlayer/pcl

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/personamanagmentlayer/pcl) · [官网](https://pclang.org) · 组织维护

**声明式 .pcl 语言：为应用中 LLM persona 编排提供治理与运行时**

PCL 是一套用于 AI persona 编排的声明式语言与工具链：.pcl 文件声明 persona 的用途、权限边界与团队/工作流中的协作方式，编译器在运行前检查最坏情况模型调用数与可观测效果，TypeScript 运行时执行文件并中介每次模型调用。提供带错误码的编译器（七种生成目标）、治理控制（工具策略、访问规则、审批、签名、审计日志）、离线回放评测、MCP/HTTP 服务、注册表与 203 个标准技能、LSP 编辑器支持。仅支持 TypeScript 运行时，未发布到 npm，需克隆仓库构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译期确定最坏情况模型调用数，拒绝无界控制流
- 运行时中介 10 类 provider，模型按 tier 声明而非绑定厂商
- 治理机制：工具策略、访问规则、人工审批、Ed25519/ML-DSA-65 签名、审计日志
- pcl eval 离线回放评测，无需 key 与网络

## 适用场景

- 将 LLM persona 接入应用前审查其权限与最坏成本
- 需要签名 persona 防漂移与审计记录的团队工作流
- 用 MCP 客户端经 stdio 调用 .pcl 声明的编排
- 离线回放验证工作流行为

## 场景标签

`提示工程` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: **PCL is a declarative language for governed AI persona orchestration.** A
> L24: It is for developers and teams who put LLM personas into applications and need
> L77: - **A runtime** that loads only a program the analyzer accepted, and mediates

## 星数曲线

```mermaid
xychart-beta
    title "personamanagmentlayer/pcl 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 47, 48, 48]
```

2026-12-03 46 → 2027-01-01 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4c76ec44f387` · [字段定义](../../DATASET.md)*
