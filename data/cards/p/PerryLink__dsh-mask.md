# PerryLink/dsh-mask

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-mask) · [官网](https://www.npmjs.com/package/dsh-mask) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供模型调用前的 PII 脱敏中间件**

作为 DeepSeek Harness 的社区插件，在用户消息进入模型前（agent/pre-step）及可选工具结果回喂前，用正则将电话、邮箱、身份证、银行卡、密钥与可选 IP 替换为可逆占位符；恢复表仅驻留本机内存与受控存储域，会话日志不含明文，还原需用户显式执行 /mask restore 并写入 0600 权限文件。纯正则实现、零外部依赖、零网络请求，并提供离线涉敏自检、OOXML 旁路扫描与可复现基准。当前不识别自由文本中的人名与地址。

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

- 模型边界自动脱敏：占位符替换后原文不进入模型请求与会话日志
- 主机侧受控恢复表，支持仅内存模式与有界淘汰
- 本地离线涉敏自检，含身份证/银行卡校验位验真与国家秘密标识硬阻断
- 零外联离线证明脚本与可复现正则基准（108 个合成样本）

## 适用场景

- 在与模型对话时避免手机号、身份证号、银行卡号等明文外泄
- 对本地文档做离线涉敏内容审计
- 工具返回结果回喂模型前同步脱敏
- 高敏感会话启用仅内存模式，退出即销毁恢复表

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: *PII masking middleware for DeepSeek Harness: regex-masks Mainland-China phones and IDs, emails, bank cards, keys, 
> L24: `dsh-mask` 是面向 DeepSeek Harness 的纯主机端 PII 遮罩中间件。在用户消息进入模型之前（`agent/pre-step`）以及可选的工具结果回喂之前（`tools/post-execute`），它将
> L58: - **模型边界自动脱敏**：拦截 `agent/pre-step`（及可选 `tools/post-execute`），将敏感实体重写为带编号占位符后再落盘和送给模型。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mask 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-21", "2026-12-26"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-27 20 → 2026-12-26 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `56f52187f4e7` · [字段定义](../../DATASET.md)*
