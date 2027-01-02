# PerryLink/dsh-defend

⭐ 37 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**DeepSeek Harness 的提示注入/越狱/密钥泄露防护插件**

DSH 插件家族成员，为 DeepSeek Harness 提供内容风险检测与审计：在 agent/pre-step、tools/pre-execute、tools/post-execute 等官方接缝上，用 72 条确定性规则（Aho-Corasick 实现的注入/越狱模式与 22 条密钥语法）扫描消息、工具参数与结果，按 allow/ask/block 裁决并写脱敏审计事件；内置递归删除门禁拒绝相对路径与非本地 SSH 目标。执行与权限决策仍交给官方 sandbox 与审批系统；不含 ML 分类器，不扫描图像与二进制载荷。通过 dsh plugin 命令经 git/npm/tarball 通道安装。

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

- 72 条确定性规则扫描提示注入、越狱与密钥语法，每条裁决留脱敏审计事件
- 危险递归删除门禁：仅放行实时工作目录内显式绝对路径，非本地 host 失败关闭
- 扫描前做 NFKC、零宽字符清理与西里尔/希腊形近字符折叠
- 提供 defend_report 工具、/defend 命令与 ctx.defend 进程内扫描服务

## 适用场景

- 为 DeepSeek Harness agent 会话拦截提示注入与越狱载荷
- 阻止工具参数中的密钥/凭证泄露并记录脱敏审计
- 防止 agent 执行危险的递归删除命令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L44: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭
> L66: |Harness|DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（已对齐 `dsh-v0.4.1-alpha.1`，2026-12-29 核验；覆盖默认 PTC `run_code` 模式下的 `

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 30 --> 38
    line [31, 32, 33, 34, 35, 36, 37, 37]
```

2026-12-03 31 → 2027-01-02 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0223310a8922` · [字段定义](../../DATASET.md)*
