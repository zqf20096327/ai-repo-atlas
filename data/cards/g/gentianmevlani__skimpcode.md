# gentianmevlani/skimpcode

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/gentianmevlani/skimpcode) · [官网](https://skimpcode.com) · 个人维护

**给 Mac 开发者的多编码 Agent 统一工作区与 0-token 本地函数**

面向 macOS Apple silicon 的原生桌面工作区，将 Claude Code、Codex、Gemini、OpenRouter、Grok、Cerebras、Ollama 等编码 Agent 汇聚一处，通过启动各 provider 自有 CLI 而非接管登录凭证。关键机制包括：把重复确定性逻辑固化为 Z3+cvc5 形式化验证、Ed25519 签名的本地 WebAssembly 函数以 0 token 响应；多账号轮换与 6 provider 配额故障转移；内置 Skimmer 编码 Agent 与 4 Agent 桌面控制。Open-Core 模式：验证器等以 Apache-2.0 开源，桌面应用源码私有但免费使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .islx 签名本地函数跨 provider 以 0 模型 token 响应，源码漂移时自动拒绝复用
- 多账号轮换与 6 provider 配额故障转移，保留线程与测试状态
- 本地调用（Owned Intelligence /local、Ollama/LM Studio/llama.cpp/MLX）全部留在本机
- Skimmer 自测基准给出成本/时长/token 对照表并附离线审计脚本

## 适用场景

- 在同一 Mac 工作区切换和轮换已付费的多个编码 Agent 订阅
- 把反复出现的确定性计算固化成本地函数以不消耗 token
- 配置额耗尽时在同一线程上故障转移到其他 provider
- 离线环境下用本地模型继续编码工作

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L42: - **Seamless Multi-Account & 6-Provider Failover:** Rotate across multiple signed-in Claude Code or Codex accounts 
> L88: SkimpCode starts the provider's own CLI or app on your Mac, where you signed in. It never asks for your password an
> L137: SkimpCode follows a transparent **Open-Core** model:

## 星数曲线

```mermaid
xychart-beta
    title "gentianmevlani/skimpcode 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9d78ba51564a` · [字段定义](../../DATASET.md)*
