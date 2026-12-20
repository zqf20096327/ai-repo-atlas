# PerryLink/dsh-defend

⭐ 34 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**DeepSeek Harness 的提示注入/越狱/密钥泄露防护插件**

作为 DeepSeek Harness 插件运行，通过 Aho-Corasick 确定性规则（72 条，覆盖提示注入 payload、越狱模式、密钥语法）在内容到达模型前扫描消息、工具参数、工具结果与 system prompt 上下文，按 allow/ask/block 三档在官方 seam 上裁决，每条裁决写脱敏审计事件。另含危险递归删除门禁。不调用模型、无网络请求、无子进程，密钥匹配文本不入日志。需要 Node ^22.19||>=24.9 与 DeepSeek Harness 宿主，通过 dsh plugin 命令安装。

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

- 72 条确定性规则：注入 payload、越狱模式、密钥语法与回归基准
- allow/ask/block 三档裁决接入官方 seam，裁决留脱敏审计事件
- 危险递归删除门禁：仅放行实时工作目录内显式绝对路径
- 纯 host、无网络无子进程，扫描全部本地完成

## 适用场景

- 给 DeepSeek Harness agent 加一层提示注入与越狱检测
- 拦截工具参数/工具结果中的 API 密钥等凭证泄露
- 防止 agent 执行 rm -rf 等危险递归删除命令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L40: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭
> L72: 2. **检测层** —— 72 条确定性规则：25 条 Prompt-Injection-Payloads 规则、25 条 Jailbreak-Detector 模式（纯 TypeScript Aho-Corasick）、来自 
> L63: |Node|`^22.19.0 \|\|>=24.9.0`|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 34]
```

2026-11-21 29 → 2026-12-20 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06095d459642` · [字段定义](../../DATASET.md)*
