# PerryLink/dsh-defend

⭐ 34 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-defend) · [官网](https://www.npmjs.com/package/dsh-defend) · 组织维护 · 中文 README

**DeepSeek Harness 的提示注入/越狱/密钥泄露防护插件**

以 DSH 插件形式为 DeepSeek Harness 提供内容风险防护：72 条确定性规则（Aho-Corasick 实现）在消息进入模型前扫描提示注入与越狱，在工具参数与工具结果中拦截密钥/凭证；命中按 allow/ask/block 三档裁决并写入脱敏审计事件。执行层不接管，决策落在官方 sandbox/审批 seam 上，审批缺失时失败关闭。支持 npm、git、tarball 三种安装通道，纯 host 无网络无原生代码。规则库是确定性的，不调用模型，无法判断全新意图。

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

- 72 条确定性规则覆盖注入、越狱、22 类密钥语法，扫描前做 NFKC 与零宽字符清理
- allow/ask/block 三档裁决接入官方审批 seam，critical 密钥一律 block
- 危险递归删除门禁：仅放行实时工作目录内的显式绝对路径目标
- 审计事件脱敏：匹配文本与密钥内容不入日志，报告缓冲有界

## 适用场景

- 为 DeepSeek Harness 的 agent 会话拦截提示注入与越狱 payload
- 在工具参数与结果中扫描并阻断 API 密钥等凭证外泄
- 防止 bash/pwsh 工具执行危险的递归删除命令
- 以 defend_report 工具或 /defend 命令查看检测统计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L34: DeepSeek Harness 的提示注入、越狱与密钥泄露防护。
> L40: DeepSeek Harness 的官方 sandbox 与审批系统负责执行层面的删除拦截；本包不替代它，也不接管执行权。本包的检测层负责官方 sandbox 不覆盖的内容风险：**提示注入/越狱**在进入模型前识别，**密钥/凭

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-defend 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 34]
```

2026-11-20 29 → 2026-12-19 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1660ecff0428` · [字段定义](../../DATASET.md)*
