# JunyuZhan/dsh-privmask

⭐ 10 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/JunyuZhan/dsh-privmask) · [官网](https://www.npmjs.com/package/dsh-privmask) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的本地脱敏插件：请求上云前遮掩敏感信息**

以 DSH 插件形式提供的本地脱敏层：出站请求在离开本机前把 API Key、PII 与中文实体（身份证、车牌、公司名等）替换为占位符，落盘日志与工具结果同样遮罩，模型返回的占位符在本地还原并保持会话内同值同号；支持跨分片流式还原、严格模式拒绝未知字段、JSONL 出境审计，并兼容 DSH 0.1.1-rc.2 至 0.2.3-alpha.3 多个宿主版本。法院案号、出生日期、涉案金额默认保留。面向使用 DeepSeek Harness 的个人与办案用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 出站脱敏覆盖 PEM/JWT/API Key、证件、银行卡、车牌、地址、公司名等类别
- 入站还原：模型输出与工具调用参数中的占位符本地还原，再出站重新脱敏
- 出境审计：每笔云端请求本地记录 JSONL，可用 audit-summary 汇总
- 对宿主事件/服务软探测自动降级，多版本 DSH 逐缝核对兼容

## 适用场景

- 把含身份证、银行卡等敏感内容的请求发给云端大模型前做本地脱敏
- 要求会话日志落盘时不出现明文敏感信息
- 办案场景下保留案号、出生日期、金额真值的同时遮掩其他实体
- 无界面部署中通过 web profile 配置文件方式使用脱敏

## 场景标签

 · 领域:隐私保护/LLM 数据安全

## 证据(README 行号)

> L7: DeepSeek Harness 本地脱敏插件：请求发往云端大模型之前，把密钥、PII 与中文实体替换为
> L24: - **多版本兼容**：对宿主事件/服务软探测、自动降级；0.1.1-rc.2 → 0.2.3-alpha.3 已逐缝核对。

## 星数曲线

```mermaid
xychart-beta
    title "JunyuZhan/dsh-privmask 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `73c8687db121` · [字段定义](../../DATASET.md)*
