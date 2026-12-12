# ricardofrugoni/sentinela-lgpd

⭐ 4 · C++ · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ricardofrugoni/sentinela-lgpd) · 个人维护

**企业向 LLM 发送文本前匿名化巴西个人数据并回填**

巴西个人数据脱敏工具，形态为 CLI、本地 HTTP 代理与 C++ 库：识别 CPF、CNPJ、电话、邮箱、银行卡、CEP、车牌、人名与地址，发送 LLM 前替换为 [CPF_1] 类 token，响应返回后还原原值，支持 token 被模型改写后的匹配。确定性检测器带校验位验证，另有自训练、纯 C++ 运行的 NER 模型处理人名与地址；映射表仅存本机并可用 OpenSSL 加密。提供 tag/mask/remove 三种模式。需将 SDK 的 base_url 指向本地代理；浏览器直接粘贴到 ChatGPT 网页的场景不覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性检测器验证校验位（CPF/CNPJ 模 11、Luhn、Anatel DDD），含 2024 新版字母数字 CNPJ
- 自研 NER 模型在 C++ 中训练与推理，无 ML 库依赖
- 同一值恒定映射同一 token，保持 LLM 指代一致性；restore 支持模型改写后的变体
- 本地代理方式接入 Anthropic/OpenAI SDK，仅改 base_url 不改代码

## 适用场景

- 客服团队用 AI 总结 WhatsApp 对话但不外发客户联系方式
- 律所/会计所用 AI 起草含 CPF、CNPJ 的文档
- HR 用 AI 筛选简历同时保护候选人个人信息
- 技术团队在公司出口统一拦截发往 LLM API 的敏感数据

## 场景标签

 · 领域:数据安全/隐私合规

## 证据(README 行号)

> L52: Pela linha de comando, `sentinela redact` protege o texto e `sentinela restore` devolve os dados. Pela aplicação, s
> L114: **2. Modelo de NER (opcional).** Nome e endereço não têm dígito verificador: só o contexto diz que "Helena Prado" 
> L146: **Binários prontos:** cada release traz `sentinela`, `sentinela-proxy` e o modelo treinado para Linux x86_64 (glib

## 星数曲线

```mermaid
xychart-beta
    title "ricardofrugoni/sentinela-lgpd 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9afaed61a3b8` · [字段定义](../../DATASET.md)*
