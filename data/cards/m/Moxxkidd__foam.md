# Moxxkidd/foam

⭐ 136 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Moxxkidd/foam) · 个人维护 · 中文 README

**让 LLM 在 Kali 上自主执行授权渗透测试的 harness**

Kali Linux 原生的 LLM 渗透测试 harness：模型自行规划攻击路径、通过 bash 驱动 Kali 已装的任意工具（无需逐工具适配），处理输出并管理 msfconsole/ssh 等交互式会话；人只需定义授权 scope 与目标。内置 scope 命令级护栏、append-only 哈希链审计与 replay/verify 只读核验，工具输出解析为原子事实写入 SQLite 索引。需 Kali 环境、Python ≥3.12 与 LLM API key，protected 模式仅支持 root 启动的 Linux。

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

- LLM 经 bash 直接使用 Kali 全部已装工具，输出落盘并记录 sha256
- 持久 PTY 会话支持 msfconsole/ssh/sqlmap 等交互式工具
- scope 护栏校验每条命令，越界拒绝并留痕
- 哈希链审计与 foam replay/verify 只读校验

## 适用场景

- 对已授权靶场让模型自主完成侦察到利用的完整攻击链
- 渗透测试结束后用审计链重放核验每一步操作
- headless/CI 中以 scope 文件约束自动化安全测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Kali 原生的 LLM 渗透测试 harness:让大模型直接使用 Kali 的完整工具链,
> L6: 模型自行规划攻击路径、选择并驱动工具、处理输出、管理交互会话;

## 星数曲线

```mermaid
xychart-beta
    title "Moxxkidd/foam 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 146
    line [39, 80, 115, 123, 125, 130, 134, 135, 136, 137, 136, 136]
```

2026-11-18 39 → 2026-12-17 136（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d605ab3c668f` · [字段定义](../../DATASET.md)*
