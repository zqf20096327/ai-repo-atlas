# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护

**面向自托管 AI/LLM 平台的授权安全评估工具（Go 单二进制）**

CatchClaw 是一个针对自托管 AI 基础设施（聊天 UI、agent 平台、推理服务器、向量数据库、MLOps 控制台）的单二进制安全评估工具，Go 编写，v6.2.0 含 408 个模块与 26 个平台档案。工作流为发现服务、探测已知坏路径与默认凭据、执行多阶段攻击链、输出 JSON/HTML/Markdown/SARIF 报告；发现结果按 confirmed/signal 置信分级并计分。每次评估要求对目标持有事先书面授权，README 明确声明未经授权访问的法律风险由使用者承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 408 个模块：101 个手写 exploit、264 个 HTTP 检查、43 条多阶段攻击链
- 26 个平台档案覆盖 Open-WebUI、Dify、LobeChat、Ollama、vLLM、Qdrant 等
- ATT&CK 映射的 DAG 编排执行，支持 dry-run 与基线 diff
- 内置 MCP 服务器、本地 OOB 验证器与 skillscan 离线供应链扫描

## 适用场景

- 对自有或获书面授权的 AI 平台做渗透测试
- 扫描推理服务器与向量数据库的未授权访问与默认凭据
- 通过 CI gate（--fail-on）在流水线中拦截新发现
- 用 skillscan 离线检查本地技能/插件包的供应链风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Authorized security assessment for self-hosted AI / LLM platforms
> L32: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L40: 5. **Hand off** the same engine to Nuclei templates, Shodan/FOFA/Hunter, or an MCP-connected assistant.

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-21"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35]
```

2026-11-27 33 → 2026-12-21 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a3f95d48f95d` · [字段定义](../../DATASET.md)*
