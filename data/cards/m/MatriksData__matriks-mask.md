# MatriksData/matriks-mask

⭐ 43 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MatriksData/matriks-mask) · 组织维护

**面向土耳其语文本的可逆 PII 脱敏 LiteLLM 护栏**

作为 LiteLLM proxy 的护栏插件运行：请求到达 LLM 提供商前，将土耳其身份证号（TCKN）、税号、IBAN、卡号、电话、姓名、地址及 KVKK 第 6 条特殊类别数据替换为占位符，响应（含流式）返回时按会话还原原值，支持土耳其语后缀元音和谐修复。检测全部在进程内完成，不向外部服务发送文本。通过 pip 安装，提供独立 CLI 与 selftest 验证命令；README 声明不检测所有个人数据且不构成法律合规保证。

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

- 土耳其语标识符检测：TCKN/VKN/IBAN/Troy 卡/车牌等，含校验位与上下文验证
- 响应端可逆还原，含流式响应与土耳其语后缀修复
- KVKK 第 6 条 12 类特殊个人数据，仅在关联到个人时脱敏
- 组织自定义 extra_regex/deny_list/allow_list 规则与行业示例配置

## 适用场景

- 面向土耳其语用户的 LLM 应用在请求发出前脱敏个人数据
- 金融、航空、医疗等行业按预设示例配置过滤行业标识符
- 通过 selftest 命令在 CI 或 Kubernetes 启动探针中验证护栏配置

## 场景标签

 · 领域:LLM 基础设施/隐私合规

## 证据(README 行号)

> L10: Reversible personal data (PII) masking for Turkish text, built as a LiteLLM
> L24: placeholders such as `<KISI_1>` ("person") and `<TCKN_1>`. When the response comes back (streaming included), the
> L88: Minimum LiteLLM version is **1.106.1** (tested with 1.106.1, 1.106.5, 1.110.2 and 1.111.0). LiteLLM `config.yaml`:

## 星数曲线

```mermaid
xychart-beta
    title "MatriksData/matriks-mask 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-19", "2027-01-02"]
    y-axis "stars" 38 --> 44
    line [39, 41, 42, 43, 43]
```

2026-12-04 39 → 2027-01-02 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `cd9004317fb4` · [字段定义](../../DATASET.md)*
