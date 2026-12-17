# PerryLink/dsh-defend

⭐ 34 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**DeepSeek Harness 的提示注入/越狱/密钥泄露防护插件**

以 DSH 插件形式为 DeepSeek Harness 提供确定性安全防护：Aho-Corasick 模式引擎移植自四个上游资产（62 条注入/越狱规则、12 条密钥语法），在 agent/pre-step、tools/pre-execute、tools/post-execute 三处拦截点对消息、工具参数、工具结果做 allow/ask/block 三档裁决，并输出脱敏的 defend/* 审计事件（不含匹配文本）。另有危险递归删除命令门禁。检测在本地完成、不调用模型、无网络请求；无审批应答者时失败关闭。2026-10-05 起冻结，不再新增功能。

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

- 三个拦截点（入站消息/工具参数/工具结果）统一 allow/ask/block 裁决模型
- 纯 TypeScript Aho-Corasick 检测引擎，62 条注入/越狱规则 + 12 条密钥语法
- 脱敏审计事件：仅规则 id/family/严重度/决策，不含匹配文本
- 失败关闭设计，无网络、无落盘、有界内存

## 适用场景

- 给运行 DeepSeek Harness 的编程 agent 加提示注入与越狱拦截
- 防止 agent 会话中的密钥泄露并留存脱敏审计记录
- 拦截危险递归删除命令，强制先 dry-run 核对目标

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: **DeepSeek Harness 的提示注入、越狱与密钥泄露防护。**
> L34: DeepSeek Harness 的提示注入、越狱与密钥泄露防护。
> L86: `dsh-defend` 在 agent 面前放了两层相互独立的防线：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 27 --> 35
    line [28, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-18 28 → 2026-12-17 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `441a43799bb2` · [字段定义](../../DATASET.md)*
