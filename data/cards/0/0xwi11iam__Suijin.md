# 0xwi11iam/Suijin

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/0xwi11iam/Suijin) · 个人维护

**面向渗透测试者的自主红队/漏洞赏金安全测试框架**

以 LangGraph 驱动的自主红队与 Web 渗透测试框架，覆盖侦察、利用、验证到报告的完整 engagement 流程。核心机制是只记录经 PoC 实际运行且目标返回预期标记的 findings，证据做内容寻址防篡改；提供 TUI/CLI、138+ 模块、已测试表面台账、本地漏洞实验环境与基准评分。仅在获得授权的系统上测试，AGPL-3.0-or-later 许可，当前 README 声明项目正在用 Rust 重写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Verified findings：仅记录 PoC 实际运行成功的发现，证据内容寻址防篡改
- 138+ 捆绑模块覆盖 recon/web/cloud/binary/exploitation/evidence
- Red Team TUI 与可脚本化 CLI，单终端驱动端到端 engagement
- 内置多服务漏洞实验环境与基准评分机制

## 适用场景

- 对授权目标执行自主化的 Web 应用渗透测试
- 漏洞赏金项目中管理已测试表面并生成证据报告
- CTF 训练中使用内置 lab 练习与基准对比
- 将 findings 映射到 CWE / OWASP / ATT&CK 做合规输出

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Autonomous red teaming — from recon to verified findings.
> L122: - **Autonomous engagement loop** — planning, recon, exploitation, validation,
> L127: - **Provider routing** — configurable model providers with fallback, per-role

## 星数曲线

```mermaid
xychart-beta
    title "0xwi11iam/Suijin 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-30"]
    y-axis "stars" 45 --> 95
    line [49, 51, 53, 54, 55, 78, 85, 86, 87, 89, 91, 91]
```

2026-12-01 49 → 2026-12-30 91（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `00d4dcdee230` · [字段定义](../../DATASET.md)*
