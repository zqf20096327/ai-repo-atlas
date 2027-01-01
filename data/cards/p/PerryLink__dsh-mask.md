# PerryLink/dsh-mask

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-mask) · [官网](https://www.npmjs.com/package/dsh-mask) · 组织维护 · 中文 README

**DeepSeek Harness 的 PII 脱敏中间件插件**

面向 DeepSeek Harness 的纯主机端 PII 遮罩插件：在用户消息进入模型前（agent/pre-step）及可选工具结果回喂前，用正则将中国大陆手机号、邮箱、身份证、银行卡、密钥与可选 IP 替换为可逆占位符；恢复表仅驻留本机内存与受控存储域，会话日志不含明文，还原需用户显式执行 /mask restore 并写入 0600 受控文件。纯正则实现、零外部依赖、零网络请求；当前仅覆盖结构化 PII，姓名、诊断、地址不脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型调用前正则脱敏 5 类结构化 PII，占位符可逆还原
- 恢复表仅存本机内存与受控存储域，日志与审计事件不含明文
- /mask audit、mask_scan_file 支持本地离线涉敏自检与 OOXML 旁路扫描
- 自带 108 样本正则基准，可本地复现 F1 指标

## 适用场景

- 对话中使用含敏感个人信息的文本而不希望原文抵达模型
- 对本地文件做涉敏内容离线审计与脱敏预览
- 让工具查询结果（日志/数据库）回喂模型前同步脱敏

## 场景标签

 · 领域:隐私保护/开发者工具

## 证据(README 行号)

> L27: `dsh-mask` 是面向 DeepSeek Harness 的纯主机端 PII 遮罩中间件。在用户消息进入模型之前（`agent/pre-step`）以及可选的工具结果回喂之前（`tools/post-execute`），它将
> L109: - **执行隔离与端到端边界**：插件本身零外联（`network:none`、`credentials:none`、`filesystem:read/write`、`storage-domain:read/write`、`se

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mask 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-21", "2026-12-28", "2027-01-01"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-02 20 → 2027-01-01 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `44eaa5b09418` · [字段定义](../../DATASET.md)*
