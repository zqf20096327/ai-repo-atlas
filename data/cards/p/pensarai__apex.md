# pensarai/apex

⭐ 351 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/pensarai/apex) · [官网](https://pensar.dev) · 组织维护

**在终端运行自主 agent 进行渗透测试的开发者工具**

Apex 是一个在终端中运行的安全测试工具，使用自主 agent 执行黑盒与白盒渗透测试，输出带严重度评分、证据和修复建议的发现。面向开发者与安全工程师：开发者可在合并 PR 前运行 /pentest 或接入 CI/CD；安全工程师可用 /operator 模式做手动调查与利用链验证，并可部署多 agent 测试。支持 TUI 与无头 CLI 两种方式，可通过 Ollama 使用本地模型，支持 MCP 工具接入与 W&B Weave 追踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 与无头 CLI 两种运行方式，无头模式适用于脚本、CI 与评测集成
- 支持 Ollama 本地模型，自动发现并刷新模型列表，无需 API key
- 支持 MCP 服务器为 agent 提供工具，可配置工具白名单
- 桌面 computer use：vision agent 可操作鼠标键盘处理原生对话框

## 适用场景

- 合并 PR 前跑 /pentest 检查漏洞
- 在 CI/CD 中以无头命令自动化安全测试
- 在 Kali 容器中用预配置工具做授权渗透测试

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI-powered penetration testing using autonomous agents — directly in your terminal. Run blackbox and whitebox pentes
> L18: - Run `/pentest` before merging a PR — catch vulnerabilities as naturally as running tests
> L113: ### Ollama (local models)

## 星数曲线

```mermaid
xychart-beta
    title "pensarai/apex 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 332 --> 352
    line [333, 337, 339, 341, 342, 344, 345, 346, 347, 349, 350, 351, 351]
```

2026-11-26 333 → 2026-12-25 351（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `49c09e3b6f5e` · [字段定义](../../DATASET.md)*
