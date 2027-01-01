# expiol/pwnterm

⭐ 73 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/expiol/pwnterm) · [官网](https://pwnterm.sh) · 个人维护 · 中文 README

**面向红队与授权安全评估的终端 AI agent**

以 CLI 形式运行的终端安全测试 agent：维护持久化 SQLite 攻击图记忆（主机、路由、多角色身份、假设与 FTS5 HTTP 流量索引），默认仅挂载 15 个核心工具，按需加载 83 个内置原语；模型声明须通过 7 个 Go 验证 oracle 才转正，另提供范围漂移告警、代理断路开关、零 MITM Chrome 抓包与 macOS Seatbelt/Linux bubblewrap 沙箱插件执行。仅用于授权测试场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 持久化攻击记忆：主机、路由、身份、假设与 FTS5 流量索引，支持 pwnterm resume
- 7 个确定性验证 oracle（bola-diff、bfla-write 等），模型结论须验证后才成立
- 默认精简模式：15 个核心工具起步，经 ToolSearch 按需加载 83 个原语
- 范围与代理断路开关：版本化 RoE、目标门控，隧道中断即切断流量

## 适用场景

- 在授权渗透测试中管理目标范围与攻击假设
- 对 API 做多角色 BOLA 复测矩阵验证
- 导出标准/高管/技术报告与离线可验证证据包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Red-team and authorized security assessment agent for your terminal.
> L36: |**Persistent hybrid attack memory**|Indexes hosts, routes, multi-role identities, hypotheses, and FTS5 HTTP traffi
> L45: 1. **Launch `pwnterm`** — Pick any model provider (DeepSeek, Claude, OpenAI, Gemini, Ollama/vLLM, or any compatible

## 星数曲线

```mermaid
xychart-beta
    title "expiol/pwnterm 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 68 --> 74
    line [69, 70, 72, 73, 73]
```

2026-12-18 69 → 2027-01-01 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c4d54d160b73` · [字段定义](../../DATASET.md)*
