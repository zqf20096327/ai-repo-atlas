# yemrealtanay/llm-hasher

⭐ 25 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yemrealtanay/llm-hasher) · 个人维护

**LLM 调用前的本地 PII 脱敏/还原创中间件**

Go 编写的 HTTP 服务与库：在应用调用 LLM 前检测文本中的敏感信息（信用卡、邮箱、姓名、地址、证件号等）并替换为 token，返回时通过 /v1/detokenize 按同一 context_id 还原。检测采用正则（结构化类型）加本地模型（默认 DistilBERT，可选 GLiNER2 或 Ollama）混合方式；token 映射存于加密 SQLite vault，密钥不出进程，支持 context TTL、批量请求与按 context 硬删除以满足删除权场景。部署以 Docker Compose 为主，也提供 Go 库与二进制运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 正则+本地 DistilBERT 混合检测，覆盖 10 类 PII
- AES-256-GCM 加密 SQLite vault，同 context 内 token 去重
- 支持 JSON 转录文本的分批窗口处理与说话人名一致脱敏
- 按 context_id 硬删除接口用于合规删除场景

## 适用场景

- 客服转录送 LLM 摘要前先脱敏
- 满足 GDPR 删除权：按 context 清除映射
- 自托管环境下对聊天/文档做 PII 处理

## 场景标签

 · 领域:LLM 基础设施/数据隐私

## 证据(README 行号)

> L5: Replace detected sensitive data with opaque tokens before calling an LLM.
> L46: - **Local PII detection** with DistilBERT by default and optional GLiNER2 or Ollama
> L48: - **Encrypted vault** — token↔value mappings stored in SQLite with AES-256-GCM encryption, keys never leave the pro

## 星数曲线

```mermaid
xychart-beta
    title "yemrealtanay/llm-hasher 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-28 23 → 2026-12-27 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c778de0a975c` · [字段定义](../../DATASET.md)*
