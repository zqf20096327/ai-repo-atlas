# 0xwi11iam/Suijin

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/0xwi11iam/Suijin) · 个人维护

**面向渗透测试者与 CTF 选手的自主红队/Web 安全测试框架**

基于 LangGraph 的安全自动化平台，覆盖规划、侦察、利用、验证、报告的完整交战循环。核心机制是只记录经过 PoC 实际运行验证的发现，证据以内容寻址、防篡改形式存储并随报告重新哈希；内核为纯标准库实现，其余功能全部以带清单的模块组成，可按权限与依赖分层启停。子进程默认运行在平台沙箱（macOS sandbox-exec / Linux Landlock）内，工具层强制执行范围与速率限制。AGPL-3.0 许可，仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 PoC 运行验证的发现记录与内容寻址证据链，支持导出与合规映射（CWE/OWASP/ATT&CK）
- 138+ 内置工具模块统一经能力与护栏层路由
- 内核纯标准库，模块带清单声明层级、依赖与权限，可插拔
- 内置多服务漏洞靶场（lab）与基准评分用于训练与评测

## 适用场景

- 对自有或获授权的 Web 目标做自动化渗透测试
- 在本地多服务靶场上训练和评估红队 agent
- 将测试发现映射到 CWE/OWASP/ATT&CK 出合规报告
- 以 TUI/CLI 单终端驱动完整红队交战并断点续跑

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Autonomous red teaming — from recon to verified findings.
> L118: - **Autonomous engagement loop** — planning, recon, exploitation, validation,
> L123: - **Provider routing** — configurable model providers with fallback, per-role

## 星数曲线

```mermaid
xychart-beta
    title "0xwi11iam/Suijin 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27"]
    y-axis "stars" 39 --> 95
    line [43, 44, 49, 51, 53, 54, 55, 78, 85, 86, 87, 89, 91, 91]
```

2026-11-28 43 → 2026-12-27 91（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1e9fb0368786` · [字段定义](../../DATASET.md)*
