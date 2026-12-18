# Moxxkidd/foam

⭐ 136 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Moxxkidd/foam) · 个人维护 · 中文 README

**给授权渗透测试者的 Kali LLM 自动化 harness**

运行于 Kali Linux 的 LLM 渗透测试 harness：模型自主规划攻击路径、选择并驱动 Kali 已装工具、处理输出并管理 msfconsole/ssh 等交互会话，用户只需定义授权 scope 与目标。关键机制包括持久 PTY 会话、工具输出解析入 SQLite 索引、scope_guard 参数级越界校验、append-only 哈希链审计与只读重放核验。限制：protected 网络隔离仅支持 root 启动的 Linux 与 CIDR，会话内后续交互输入不作参数级校验，本地哈希链未外部锚定。Python ≥3.12，GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久 PTY 会话一等支持 msfconsole/ssh/sqlmap 等交互式工具
- scope_guard 对启动命令做参数级授权范围校验并全程留痕
- append-only JSONL 哈希链审计，replay 先校验后重放、链断即拒
- nmap/sqlmap/gobuster 等输出自动解析为原子事实写入 SQLite 索引

## 适用场景

- 在拥有书面授权的渗透测试中让模型自主完成侦察与利用链
- HTB/靶场演练中记录可重放校验的测试审计链
- 教学场景演示 LLM 驱动 Kali 工具链的完整流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Kali 原生的 LLM 渗透测试 harness:让大模型直接使用 Kali 的完整工具链,
> L6: 模型自行规划攻击路径、选择并驱动工具、处理输出、管理交互会话;
> L36: - **scope 护栏**:启用 `scope_guard` 后,每条 `run_command` 与 `session_open`

## 星数曲线

```mermaid
xychart-beta
    title "Moxxkidd/foam 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 75 --> 142
    line [80, 115, 123, 125, 130, 134, 135, 136, 137, 136, 136]
```

2026-11-19 80 → 2026-12-18 136（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `05f6330e1eb1` · [字段定义](../../DATASET.md)*
