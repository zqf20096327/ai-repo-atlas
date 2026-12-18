# seojoonkim/prompt-guard

⭐ 182 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/seojoonkim/prompt-guard) · 个人维护

**为 LLM agent 检测并拦截 prompt injection 的 Python 安全库**

以规则库为核心的 prompt injection 防御引擎：内置 840+ 条模式覆盖注入、越狱、MCP 滥用、反向 shell、隐写外传等威胁，输出 SAFE 到 CRITICAL 的五级严重度评分；支持 10 种语言检测、Base64/ROT13/同形字等混淆解码、输出侧 DLP（15+ 密钥格式脱敏）、canary token 探测系统提示词抽取，以及带哈希链防篡改的 JSONL 日志。提供 CLI、Python API、HTTP 容器服务与 SHIELD.md 分类合规输出；可选接入模式更新 API 与本地/云端 LLM 语义检测（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 840+ 条检测模式，覆盖注入、越狱、MCP 滥用、隐写外传等类别
- 10 种语言检测与 Base64/ROT13/URL/同形字等混淆解码
- 输出侧 DLP 扫描 LLM 回复中的凭据泄漏并脱敏（15+ 密钥格式）
- 可选语义检测：Ollama/LM Studio/vLLM 本地服务或 BYOK 云端模型

## 适用场景

- 给能读邮件、执行代码的 agent 加一层输入注入拦截
- 扫描 LLM 回复防止 API key 等凭据外泄
- 以 SIEM 兼容日志审计 agent 安全事件
- 离线环境下用内置规则库做检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13:  Prompt injection defense for any LLM agent
> L81: |🔍 **840+ Patterns**|Jailbreaks, injection, MCP abuse, reverse shells, skill weaponization, steganographic exfiltra
> L348: ## 🧠 Semantic Detection (Optional, v3.7.0)

## 星数曲线

```mermaid
xychart-beta
    title "seojoonkim/prompt-guard 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-09", "2026-12-18"]
    y-axis "stars" 179 --> 183
    line [180, 181, 182, 182]
```

2026-11-19 180 → 2026-12-18 182（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c5a9960c4eb8` · [字段定义](../../DATASET.md)*
