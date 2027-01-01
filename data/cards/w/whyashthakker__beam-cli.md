# whyashthakker/beam-cli

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/whyashthakker/beam-cli) · [官网](https://www.agentbeam.com) · 组织维护

**为 AI agent 提供本地安全监控层的 CLI 与 hooks 工具**

AgentBeam 是面向本机 AI agent 的本地安全层：beam CLI 检测机器上已安装的 agent，为其安装原生 hooks，捕获 agent 与 MCP 活动并按本地策略执行审批、拦截、脱敏或记录，批准的遥测发送到 dashboard。支持 27 个 agent 的原生 hook 集成，可选接入 TypeSafe Jev 或任意 OpenAI 兼容 LLM 做动作判定（默认关闭，需自备 API key），另有可选的应用日志监控与 CVE 检查。npm 全局安装，附 WipeBench 安全基准（需 Python 3.11+ 与 Docker daemon）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个 agent 的原生 hook/plugin 集成，setup 自动检测已安装 agent
- 按策略对环境变量、密钥、破坏性命令、MFP 写操作等执行审批/拦截/脱敏
- 可选 beam judge：OpenAI 兼容端点（含 Ollama/vLLM）或自有决策服务做动作裁决
- WipeBench 基准：112 个评分场景、12 类别，附无 key 冒烟测试

## 适用场景

- 为团队内的 Claude Code/Cursor 等 agent 统一配置安全策略与审批
- 管理组织内 MCP server 的可见性与封禁
- 监控运行中的应用日志并在疑似攻击时告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AgentBeam is a local security layer for AI agents. `beam` is the AgentBeam CLI. It installs hooks for the agents det
> L79: Beam now provides **27 native agent hook/plugin integrations**, covering prompts, pre-tool calls, results, failures

## 星数曲线

```mermaid
xychart-beta
    title "whyashthakker/beam-cli 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `85603e4f3a03` · [字段定义](../../DATASET.md)*
