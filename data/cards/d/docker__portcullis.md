# docker/portcullis

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/docker/portcullis) · 组织维护

**Go 库：检测并脱敏文本中的 API 令牌与云凭证**

用 Go 编写的密钥脱敏库，对任意文本执行检测与脱敏（Redact/Contains），内置约 240 条规则，覆盖云厂商、CI 平台、LLM 提供商、支付、通信与 PII 等类别。采用 Aho–Corasick 关键词预筛，干净输入不触发正则；默认标记 [REDACTED] 幂等，多阶段脱敏不放大。附 CLI 工具 portcullis-scan 可扫描文件或目录，以退出码接入 CI 门禁。规则集源自 docker/mcp-gateway 的 secretsscan 包并扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置约 240 条检测规则，覆盖云凭证、CI 令牌、LLM key、支付与 PII
- Aho–Corasick 关键词预筛，干净输入零正则、零分配
- Redact 幂等设计，多阶段脱敏不放大
- portcullis-scan CLI 以退出码门控 CI 流水线

## 适用场景

- 日志或错误上报管道中自动抹除泄漏的凭证
- LLM agent 输出回传第三方前清洗密钥
- CI 中扫描代码库防止密钥入库

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: A tiny Go library that detects and redacts API tokens, cloud
> L17: LLM agents, log pipelines, error reporters, and anything else that
> L82: - LLM / AI providers — OpenAI, Anthropic, DeepSeek, Google (AIza),

## 星数曲线

```mermaid
xychart-beta
    title "docker/portcullis 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-24 17 → 2026-12-23 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5598907d2898` · [字段定义](../../DATASET.md)*
