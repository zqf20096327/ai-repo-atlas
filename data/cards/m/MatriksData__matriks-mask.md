# MatriksData/matriks-mask

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/MatriksData/matriks-mask) · 组织维护

**面向土耳其语文本的可逆 PII 脱敏 LiteLLM 防护栏**

以 LiteLLM guardrail 插件形式运行：请求到达 LLM 提供商前，将 TCKN、VKN、IBAN、卡号、电话、人名、地址及 KVKK 第 6 条特殊类别等替换为占位符，响应返回时（含流式）将占位符还原，附土耳其语后缀元音和谐修复。检测全部在进程内完成，不向外部服务发送文本。通过 config.yaml 接入，支持 per-request 启用、组织自定义 regex 规则与行业示例配置；README 明确提示不保证检出全部个人数据，不构成法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 土耳其语标识符检测：TCKN/VKN/IBAN/Troy 卡/车牌等，带校验位与上下文验证
- 响应还原（含流式），支持土耳其语词尾元音和谐修复
- KVKK art.6 特殊类别 12 类，仅在与个人关联时脱敏
- 组织可通过 extra_regex/deny_list/allow_list 配置扩展规则，含 8 个行业示例

## 适用场景

- 土耳其语场景下对接 LiteLLM 代理时对请求做 PII 脱敏
- KVKK 合规流程中的技术性脱敏措施
- 用 CLI 在不接 LiteLLM 的情况下测试文本脱敏效果

## 场景标签

 · 领域:LLM 基础设施/隐私防护

## 证据(README 行号)

> L10: Reversible personal data (PII) masking for Turkish text, built as a LiteLLM
> L88: Minimum LiteLLM version is **1.106.1** (tested with 1.106.1, 1.106.5, 1.110.2 and 1.111.0). LiteLLM `config.yaml`:
> L22: Before a request reaches the LLM provider, values such as Turkish ID numbers (TCKN), tax numbers (VKN), IBANs, card

## 星数曲线

```mermaid
xychart-beta
    title "MatriksData/matriks-mask 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-19", "2026-12-21"]
    y-axis "stars" 21 --> 45
    line [23, 30, 32, 34, 38, 39, 41, 42, 43, 43]
```

2026-11-25 23 → 2026-12-21 43（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b43d731006bb` · [字段定义](../../DATASET.md)*
