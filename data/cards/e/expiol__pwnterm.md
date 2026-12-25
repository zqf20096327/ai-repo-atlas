# expiol/pwnterm

⭐ 73 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/expiol/pwnterm) · [官网](https://pwnterm.sh) · 个人维护 · 中文 README

**终端内红队与安全评估 agent：持久化攻击记忆与证据验证**

面向授权安全测试的终端 agent：以 SQLite 攻击图在上下文压缩后保留已发现资产、凭据与测试假设，支持 pwnterm resume 续跑中断任务；将模型断言先记为候选，仅经确定性 oracle 验证或操作员确认后才升为已验证发现，并生成可离线复放的 Proof Capsule 与多格式报告。提供 scope 门禁、fail-closed 代理锁定、持久 shell、受控浏览器与 /remote 多节点协同；插件需签名并运行于 OS 沙箱，安装须逐次审批。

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

- SQLite 攻击图持久化会话记忆，断点续跑
- 确定性 oracle 与负控制区分候选线索与已验证发现
- 默认零开放端口、fail-closed 代理锁定与 Target Gate 范围管控
- 签名插件运行于 macOS Seatbelt / Linux bubblewrap 沙箱

## 适用场景

- 授权渗透测试中跨会话保留已发现主机与凭据
- 以可复放证据包验证漏洞发现的真实性
- 通过本地模型端点在离线环境运行评估流程
- 多节点协同管理 SSH 跳板与内网 worker

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  An out-of-the-box red-team and security assessment agent for your terminal.
> L60: 1. **Run `pwnterm`** and choose any model on first launch (DeepSeek, Claude, OpenAI, Gemini, local Ollama/vLLM, or 
> L71: 3. **Verify with Oracles** — Records model assertions as candidates first; promotes findings to verified truth only

## 星数曲线

```mermaid
xychart-beta
    title "expiol/pwnterm 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 68 --> 74
    line [69, 70, 72, 73, 73]
```

2026-12-18 69 → 2026-12-25 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `579eff701789` · [字段定义](../../DATASET.md)*
