# PerryLink/dsh-defend

⭐ 37 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供提示注入、越狱与密钥泄露防护的插件**

DeepSeek Harness 的安全插件，提供两层防线：危险递归删除门禁（拒绝相对路径与非本地 SSH 路径）与 72 条确定性规则的检测层，覆盖提示注入、越狱模式与密钥语法，在内容到达模型前于官方 seam 上产出 allow/ask/block 决策，并写入脱敏审计记录。检测为纯 TypeScript 实现，不调用模型、无网络请求、不落盘。通过 dsh plugin 命令安装，要求 Node ^22.19.0 或 >=24.9.0。核心防护能力已并入 dsh-security-pack，本仓停止新功能迭代。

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

- 72 条确定性规则：25 条注入、25 条越狱、22 条密钥语法，含零宽字符清理与形近字符折叠
- 危险递归删除门禁：仅放行实时工作目录内的显式绝对路径，非本地 host 一律拒绝
- 所有决策写入脱敏审计事件，密钥匹配只留类型不留文本
- 纯本地扫描：无网络、无子进程、不落盘文件

## 适用场景

- 为 DeepSeek Harness agent 会话拦截提示注入与越狱载荷
- 防止 agent 工具参数中的 API 密钥等凭证外泄
- 保护本地文件系统不被 agent 执行危险的递归删除

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: **DeepSeek Harness 的提示注入、越狱与密钥泄露防护。**
> L44: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭
> L67: |Node|`^22.19.0 \|\|>=24.9.0`|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-28", "2027-01-01"]
    y-axis "stars" 30 --> 38
    line [31, 32, 33, 34, 35, 36, 37, 37]
```

2026-12-02 31 → 2027-01-01 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `507bf587400b` · [字段定义](../../DATASET.md)*
