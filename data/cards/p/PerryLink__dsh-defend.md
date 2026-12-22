# PerryLink/dsh-defend

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供提示注入/越狱/密钥泄露的检测防护插件**

以 DeepSeek Harness 插件形式发布的安全组件：用 72 条确定性规则（Aho-Corasick 匹配）在消息、工具参数、工具结果等接缝上扫描提示注入、越狱与密钥，按 allow/ask/block 三档裁决并写脱敏审计事件；另含危险递归删除门禁。不调用模型、无网络请求，检测在内容到达模型之前完成；执行权威仍在官方 sandbox 与审批系统。支持 npm/git/tarball 三种安装通道，需 Node 22.19+/24.9+。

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

- 72 条确定性规则覆盖注入、越狱与 22 条密钥语法，含 NFKC 与形近字符折叠
- 在 agent/pre-step、tools/pre-execute 等宿主接缝上做 allow/ask/block 裁决并留脱敏审计
- 危险递归删除门禁要求显式绝对路径且不触碰受保护前缀
- 红队基准 105 样本逐类 P/R/F1 可复现

## 适用场景

- 给 DeepSeek Harness agent 加一层提示注入与密钥泄露的确定性检测
- 拦截工具调用中的危险递归删除命令
- 在会话日志中留存脱敏的检测审计记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L34: DeepSeek Harness 的提示注入、越狱与密钥泄露防护。
> L40: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭
> L63: |Node|`^22.19.0 \|\|>=24.9.0`|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-22"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 33, 34, 35, 35]
```

2026-11-23 30 → 2026-12-22 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5315719374b7` · [字段定义](../../DATASET.md)*
