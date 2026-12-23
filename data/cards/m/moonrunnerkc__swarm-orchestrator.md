# moonrunnerkc/swarm-orchestrator

⭐ 113 · TypeScript · ISC · 推送 2026-12-16 · [GitHub](https://github.com/moonrunnerkc/swarm-orchestrator) · [官网](https://github.com/moonrunnerkc/swarm-orchestrator#readme) · 个人维护

**本地编码 agent：改代码并用独立验证器签名证据**

面向在 git 仓库中执行工程任务的开发者：本地模型在副本树上修改代码，独立包 Swarm Verify（不含语言模型）在干净 checkout 上于基线与变更两端重跑项目检查，逐项判定需求并签名，返回 patch 与报告。编码模型不可代写检查结论，无执行证据的需求标记为 unverified。机制上依赖 Node 22.13+、git、Ollama 或 OpenAI 兼容端点，默认在无网络容器中执行命令与检查，--host 可宿主运行但报告会标注非隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 验证器独立于语言模型，重跑基线与变更两端检查并签名结果
- 检查用例由另一次模型调用起草，用户可批准、编辑或拒绝
- 仓库规范（swarm init --learn）经审批后成为每次运行的检查需求
- 对触碰单次令牌等场景自动加入安全需求，用真实请求从独立容器检查

## 适用场景

- 让本地模型完成带测试验证的代码修改任务
- 为仓库沉淀团队规范并在每次运行中自动检查
- 对涉及单次令牌等安全敏感变更做请求级检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Swarm is a coding agent whose results are judged by a verifier it cannot influence.
> L13: `swarm run` is the loop around the verifier. Give it an engineering task in a git repository:
> L25: - Node 22.13 or newer, and git.

## 星数曲线

```mermaid
xychart-beta
    title "moonrunnerkc/swarm-orchestrator 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-12", "2026-12-23"]
    y-axis "stars" 111 --> 114
    line [113, 112, 113, 113]
```

2026-11-24 113 → 2026-12-23 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c11283666c9` · [字段定义](../../DATASET.md)*
