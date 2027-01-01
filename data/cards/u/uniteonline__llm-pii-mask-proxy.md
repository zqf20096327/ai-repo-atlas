# uniteonline/llm-pii-mask-proxy

⭐ 4 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/uniteonline/llm-pii-mask-proxy) · [官网](https://modelseed.dev/docs/sensitive-data-masking-api-proxy/) · 组织维护

**本地代理：调用 LLM API 前掩码密钥与个人信息并支持还原**

Modelseed 工程团队发布的 Node.js 本地代理（MIT，零外部依赖），在向任意 OpenAI 或 Anthropic 兼容网关转发请求前，于内存中可逆地掩码 API 密钥、JWT、数据库连接串、PEM 私钥，以及邮箱、俄罗斯电话、СНИЛС、ИНН、银行卡号（Luhn 校验）、私有 IP 等 152-ФЗ 个人数据；响应中以占位符还原，支持 JSON 与跨 SSE 分块还原，不落盘，并通过 X-PII-Masked-Count 返回替换计数。另提供 Modelseed 网关侧的同款掩码功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- secrets/pii 两种掩码模式，全部在内存完成（0 落盘）
- SSE 流式响应中跨分块还原占位符 <<MS_MASK_...>>
- 兼容任意 OPENAI_BASE_URL / ANTHROPIC_BASE_URL 网关
- 诊断响应头 X-PII-Masked-Count 返回替换实体数

## 适用场景

- 团队接入 DeepSeek/Claude/GPT API 时防止密钥与凭据外泄
- 俄罗斯 152-ФЗ 合规场景下向 LLM 提交含个人数据的请求
- 代理部署在每台开发者笔记本上做本地流量脱敏

## 场景标签

 · 领域:LLM 基础设施/隐私代理

## 证据(README 行号)

> L3: Открытый (MIT, 0 внешних зависимостей) локальный прокси для **обратимой маскировки секретов и персональных данных (1
> L5: Создан инженерной командой **Modelseed** (Агрегатор API нейросетей без VPN → · DeepSeek API ключ → · Claude API в Ро

## 星数曲线

```mermaid
xychart-beta
    title "uniteonline/llm-pii-mask-proxy 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f41b0391949b` · [字段定义](../../DATASET.md)*
