# Moxxkidd/foam

⭐ 137 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Moxxkidd/foam) · 个人维护 · 中文 README

**给授权渗透测试者的 Kali 原生 LLM agent harness**

运行在 Kali Linux 上的渗透测试 harness：大模型自主规划攻击路径、驱动 bash 调用 Kali 任意已装工具、处理输出并管理交互会话（持久 PTY 支持 msfconsole/ssh/sqlmap）。人只需定义授权范围。关键机制包括 scope_guard 参数级护栏、protected 模式 Linux 网络隔离边界、append-only JSONL 哈希链审计与 foam replay/verify 只读核验；nmap/sqlmap 等输出解析为原子事实写入 SQLite 索引。需 Kali/Linux、Python ≥3.12，API key 走环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 经 bash 使用 Kali 任意已装工具，持久 PTY 一等支持交互式工具
- scope_guard 参数级护栏 + protected 模式 Linux 网络隔离边界
- append-only JSONL 哈希链审计，replay/verify 只读校验与重放
- 工具输出自动解析写入 SQLite 索引（hosts/ports/creds/vulns/loot）

## 适用场景

- 在明确授权的渗透测试中让模型自主驱动 Kali 工具链
- 需要逐条可重放校验的审计链的安全测试 engagement
- 教学与靶场演练中的自动化攻击链执行

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Kali 原生的 LLM 渗透测试 harness:让大模型直接使用 Kali 的完整工具链,
> L6: 模型自行规划攻击路径、选择并驱动工具、处理输出、管理交互会话;

## 星数曲线

```mermaid
xychart-beta
    title "Moxxkidd/foam 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 129 --> 138
    line [130, 134, 135, 136, 137, 136, 137, 137]
```

2026-11-23 130 → 2026-12-22 137（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b995d7539424` · [字段定义](../../DATASET.md)*
