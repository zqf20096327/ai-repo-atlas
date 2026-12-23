# Nahuel990/Baldanders

⭐ 27 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/Nahuel990/Baldanders) · [官网](https://nahuel990.github.io/Baldanders/) · 个人维护

**云端 LLM 的本地隐私防火墙：发出前抹除个人数据**

Baldanders 在本机对发往云端 LLM（Claude Code、Codex、Grok CLI）的文本做三层脱敏：用户自定义规则、确定性检测器（邮箱、电话、银行卡、IBAN、55+ 种国家证件号、密钥，带校验位验证）、可选的多语言姓名/地址 AI 模型（约 320 MB，离线运行）。匹配项替换为 [PERSON_1] 等占位 token，回复到达后在本地还原。token 映射表、会话记录加密存于本机，密钥放系统钥匙串。面向需要把真实客户/员工数据交给 AI 编码工具的团队。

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

- 三层本地检测：自定义规则、带校验位验证的确定性检测器、可选多语言 NER 模型
- token 替换-还原机制，AI 侧只见占位符，映射表不出本机
- 会话加密存储，密钥置于系统钥匙串（macOS/Windows/Linux）
- 提供不连 AI 的独立 scrub 命令供脚本管道使用

## 适用场景

- 团队在 Claude Code/Codex 中处理含真实客户姓名、证件号的代码与文档
- 合规要求下把个人数据送入已购订阅的 LLM 工具
- 脚本管道中对文本做纯本地 PII 脱敏

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: Baldanders is a local personal-data firewall for cloud LLMs. You use Claude Code, Codex or Grok as usual. Names, em
> L41: Claude Code and Codex are coding agents: Baldanders talks to them through their command-line tools, so replies come
> L43: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "Nahuel990/Baldanders 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `93535e6fe95e` · [字段定义](../../DATASET.md)*
