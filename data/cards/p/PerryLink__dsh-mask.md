# PerryLink/dsh-mask

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-mask) · [官网](https://www.npmjs.com/package/dsh-mask) · 个人维护 · 中文 README

**为 DSH 智能体会话提供 PII 脱敏的中间件插件**

面向 DeepSeek Harness（DSH）的纯主机端 PII 遮罩插件：消息进入模型前将电话、邮箱、身份证、银行卡、密钥（可选 IP）重写为占位符，工具结果亦可遮罩；占位符到原文的恢复表只存内存与受控 `dsh_mask` 存储域，原文绝不写会话日志，唯一显式还原面 `/mask restore` 以 0600 权限文件交付。纯正则实现、零网络请求、无模型调用，支持 `/mask` 命令与 `mask_test` 工具；姓名/地址识别需 NER 未捆绑，电话与身份证仅匹配中国大陆格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent/pre-step 与 tools/post-execute 两级遮罩作用域，可组合配置
- 恢复表仅存内存与受控存储域，审计事件只记计数与类型分布
- 纯正则、零依赖、无网络请求与模型调用，加载期对未实现模式响亮失败
- 108 个合成样本基准（Macro F1 0.972）可复现

## 适用场景

- 让智能体会话中不出现电话、身份证等个人数据明文
- 团队要求会话日志不含 PII 的合规场景
- 工具结果回喂模型前遮蔽密钥等敏感串

## 场景标签

 · 领域:开发者工具/隐私安全

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端 PII 遮罩中间件：电话、邮箱、身份证、银行卡、密钥在模型边界变成占位符，恢复表只留在你自己的机器上。
> L29: dsh plugin --profile <name> add dsh-mask
> L46: 发消息给模型之前，`dsh-mask` 先把里面的电话、邮箱、身份证、银行卡、密钥换成 `<PHONE_1>` 这样的占位符——模型看到的、会话日志记下的，都只有占位符。真正的原文只存在主机侧的恢复表里（内存 + 受控的 `dsh

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mask 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-21", "2026-12-23"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-24 19 → 2026-12-23 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `01fa0676688c` · [字段定义](../../DATASET.md)*
