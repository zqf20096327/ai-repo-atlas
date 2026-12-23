# PerryLink/dsh-defend

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**DeepSeek Harness 的提示注入/越狱/密钥泄露防护插件**

以 DSH 插件形式为 DeepSeek Harness 提供内容风险检测：72 条确定性规则（Aho-Corasick 匹配）覆盖提示注入、越狱模式与 22 条密钥语法，在 agent/pre-step、tools/pre-execute、tools/post-execute 等官方 seam 上按 allow/ask/block 三档裁决，每次裁决写入脱敏审计事件。另含危险递归删除门禁。检测发生在内容到达模型之前，绝不调用模型；执行权保留给官方 sandbox 与审批系统。通过 dsh plugin 命令安装，支持 Node ^22.19 || >=24.9。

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

- 72 条确定性规则：25 条注入、25 条越狱、22 条密钥语法
- allow/ask/block 三档裁决与脱敏审计事件
- 危险递归删除门禁（rm -rfv / Remove-Item -Recurse 等）
- 无网络请求、无子进程、匹配文本不入日志

## 适用场景

- 给 DeepSeek Harness agent 会话加提示注入与越狱拦截
- 防止工具参数或结果中的 API 密钥被泄露
- 阻止 agent 执行危险的递归删除命令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L36: DeepSeek Harness 的提示注入、越狱与密钥泄露防护。
> L74: 2. **检测层** —— 72 条确定性规则：25 条 Prompt-Injection-Payloads 规则、25 条 Jailbreak-Detector 模式（纯 TypeScript Aho-Corasick）、来自 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36]
```

2026-11-24 30 → 2026-12-23 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2b078a7f8457` · [字段定义](../../DATASET.md)*
