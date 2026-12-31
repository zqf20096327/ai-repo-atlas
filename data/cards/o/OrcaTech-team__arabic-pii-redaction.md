# OrcaTech-team/arabic-pii-redaction

⭐ 3 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/OrcaTech-team/arabic-pii-redaction) · [官网](https://orcatech.online) · 组织维护

**向模型发送前脱敏阿拉伯语 PII 的 Node 库：18 类实体、6 种策略、可逆保险库**

面向埃及、沙特、阿联酋场景的个人数据脱敏库：scan 给出实体类型与字符偏移，redact 按 label/mask/hash/token/remove/keep 六种策略处理，token 策略经会话 vault 可逆还原；识别基于校验位、正则与人名词典，检测路径无模型参与、完全离线。附带本地 OpenAI 兼容代理：请求脱敏转发、响应还原 token。含 58 篇 110 条人工标注语料的基准与 CLI。名称识别依赖词典，生僻转写会漏检；仅三国格式有校验，其他阿拉伯国家走通用模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 类实体识别：身份证/居留号含 Luhn 与校验位验证，支持阿拉伯-印度数字
- 六种脱敏策略按类型配置，token 策略经会话 vault 可逆还原
- 本地 OpenAI 兼容代理：请求脱敏转发、响应还原，上游不接触原值
- 58 篇 110 条人工标注语料的基准测试，CLI 每命令支持 --json

## 适用场景

- 客服/工单文本进入 LLM 前脱敏阿拉伯语个人数据
- 通过本地代理调用 OpenAI 时拦截敏感字段
- 分析场景用 hash 策略跨文档关联且不暴露原值

## 场景标签

 · 领域:数据隐私/脱敏工具

## 证据(README 行号)

> L3:  Remove Egyptian, Saudi and Emirati personal data before it reaches a model: 18 entity types, six redaction policies
> L110: OPENAI_BASE_URL=http://127.0.0.1:8787/v1 npx pii proxy --upstream https://api.openai.com/v1
> L142: - Detection is deterministic and offline: no model runs in the detection path.

## 星数曲线

```mermaid
xychart-beta
    title "OrcaTech-team/arabic-pii-redaction 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d0429792ccde` · [字段定义](../../DATASET.md)*
