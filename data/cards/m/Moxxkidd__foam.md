# Moxxkidd/foam

⭐ 138 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Moxxkidd/foam) · 个人维护 · 中文 README

**在授权范围内让大模型自主驱动 Kali 工具链完成渗透测试**

Kali 原生的 LLM 渗透测试 harness：模型自行规划攻击路径、选择并驱动工具、管理交互会话，人只需定义授权 scope 与目标。提供持久 PTY 会话支持 msfconsole/ssh 等交互工具、工具输出解析为 SQLite 事实索引、scope_guard 参数级护栏与 Linux protected 网络隔离、append-only 哈希链审计与只读重放核验。提供 TUI/headless 两种运行方式，需 Python ≥3.12 与 Kali Linux 环境；protected 模式要求 root 启动的 Linux 及 iproute2/nftables/conntrack。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 经 bash 直接使用 Kali 任意已装工具，无需逐工具适配
- 持久 PTY 会话支持 msfconsole/ssh/sqlmap 等交互式工具
- scope 护栏 + protected 网络隔离（netns/CIDR/固定 IP 绑定）
- append-only 哈希链审计，foam replay/verify 校验与重放

## 适用场景

- 对自有授权靶场（Juice Shop/Metasploitable2/HTB）做自动化渗透演练
- 安全教学中演示模型自主决策的完整攻击链
- 需要可审计、可重放证据链的授权渗透测试项目

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Kali 原生的 LLM 渗透测试 harness:让大模型直接使用 Kali 的完整工具链,
> L6: 模型自行规划攻击路径、选择并驱动工具、处理输出、管理交互会话;
> L27: - **自由 bash + 智能输出层**:LLM 通过 bash 使用 Kali 任意已装工具,

## 星数曲线

```mermaid
xychart-beta
    title "Moxxkidd/foam 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 135 --> 139
    line [136, 137, 136, 137, 138, 138]
```

2026-12-03 136 → 2027-01-02 138（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8b4b1ff469c9` · [字段定义](../../DATASET.md)*
