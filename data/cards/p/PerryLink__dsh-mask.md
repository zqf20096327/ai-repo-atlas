# PerryLink/dsh-mask

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-mask) · [官网](https://www.npmjs.com/package/dsh-mask) · 个人维护 · 中文 README

**DSH 插件：在个人数据抵达模型前脱敏为占位符**

面向 DeepSeek Harness 的主机端 PII 遮罩中间件，以 Cordis effect 挂载在 agent/pre-step 与 tools/post-execute 边界，把电话、邮箱、身份证、银行卡、密钥及可选 IP 重写为占位符，恢复表仅存内存与受控 dsh_mask 存储域，原文绝不写会话日志；提供 /mask status/on/off/restore 命令与 mask_test 工具。纯正则、零网络请求，仅支持中国大陆电话与身份证格式，姓名与地址识别需 NER（预留未实现），检测模式只有 regex。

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

- 请求前把 5 类 PII 替换为占位符，原文只存恢复表（内存+受控存储域）
- /mask restore 显式还原，原文以 0600 权限文件交付，日志只记路径
- 108 样本基准 Macro F1 0.972，可用 node benchmark/run.mjs 复现
- 失败关闭：未实现 mode、未知 scope 在加载期响亮失败

## 适用场景

- 在 agent 会话中防止电话、身份证、密钥等进入模型上下文与日志
- 对工具执行结果文本做二次遮罩后再回喂模型
- 审计日志需要不含 PII 明文的合规场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的纯主机端 PII 遮罩中间件：电话、邮箱、身份证、银行卡、密钥在模型边界变成占位符，恢复表只留在你自己的机器上。
> L46: 发消息给模型之前，`dsh-mask` 先把里面的电话、邮箱、身份证、银行卡、密钥换成 `<PHONE_1>` 这样的占位符——模型看到的、会话日志记下的，都只有占位符。真正的原文只存在主机侧的恢复表里（内存 + 受控的 `dsh
> L269: |Harness|DeepSeek Harness `dsh-v0.3.0-rc.4`（2026-12-18 已核验）：`engines.dsh >=0.2.3-0 <0.4.0-0`；默认 scope 为 `messages 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mask 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-20"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-21 18 → 2026-12-20 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9ccdee7f3a5f` · [字段定义](../../DATASET.md)*
