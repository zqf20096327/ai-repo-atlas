# PerryLink/dsh-defend

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供提示注入/越狱/密钥泄露检测防护插件**

面向 DeepSeek Harness 的安全插件：在消息、工具参数与工具结果等宿主接缝上以 72 条确定性规则（Aho-Corasick 与密钥语法）扫描提示注入、越狱与密钥泄露，按 allow/ask/block 三档裁决并写入脱敏审计事件，另含递归删除门禁。检测在内容到达模型前完成，不调用模型、无网络请求。通过 dsh plugin 命令安装，需 Node ^22.19.0 或 >=24.9.0。维护状态曾于 2026-10-05 冻结，2026-12-16 起恢复功能开发。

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

- 72 条确定性规则：25 条注入 payload、25 条越狱模式、22 条密钥语法
- allow/ask/block 三档裁决，每次裁决生成脱敏审计事件
- 递归删除门禁要求显式绝对路径且不触碰受保护前缀
- 扫描前做 NFKC 归一化、零宽字符清理与形近字符折叠

## 适用场景

- 为 DeepSeek Harness agent 会话拦截提示注入与越狱输入
- 在工具参数与结果中检测并阻断密钥/凭证外泄
- 防止 agent 执行危险的递归删除命令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: **DeepSeek Harness 的提示注入、越狱与密钥泄露防护。**
> L44: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭
> L76: 2. **检测层** —— 72 条确定性规则：25 条 Prompt-Injection-Payloads 规则、25 条 Jailbreak-Detector 模式（纯 TypeScript Aho-Corasick）、来自 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 34, 35, 36, 36]
```

2026-11-25 31 → 2026-12-24 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `685b8b1fef45` · [字段定义](../../DATASET.md)*
