# sepiol026-wq/Kestrel

⭐ 73 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/sepiol026-wq/Kestrel) · 个人维护

**面向授权安全测试者的自主黑客 AI agent**

运行于终端与 Telegram 的自主 AI agent，覆盖渗透测试、红队、漏洞研究、逆向工程与系统运维五大领域：读取目标输出后规划、执行命令、校验结果并持续迭代。机制上提供主机直连 Code Mode（单脚本执行多步操作）、集成 Camoufox 隐身浏览器、代码库知识图谱、可加载的 markdown 技能库，并经 shell 驱动 nmap/sqlmap/hashcat 等常见安全工具。通过 install.sh 脚本或源码安装，需 Python 3.11+ 与模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主执行循环：计划-行动-观察-修正，长任务后台运行
- Code Mode 将多步工作折叠为单个主机端 Python 脚本
- 集成 Camoufox 隐身浏览器应对反爬墙
- markdown 技能库按需加载，支持自定义后 /reload skills

## 适用场景

- 对自己拥有或获授权测试的服务器做侦察与渗透测试
- 在终端里让 agent 自主完成扫描、构建、迁移等长任务
- 通过 Telegram 在手机上继续与 agent 会话
- 基于 AST 依赖图审计代码库并构造 PoC

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L10: **Kestrel Agent** is an autonomous AI agent for hacking: penetration testing,
> L34: Every path runs through the same loop: the agent reads real output, not
> L40: ### Autonomous execution loop

## 星数曲线

```mermaid
xychart-beta
    title "sepiol026-wq/Kestrel 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 24 --> 77
    line [28, 56, 61, 65, 66, 67, 68, 69, 70, 73, 73]
```

2026-11-30 28 → 2026-12-29 73（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4ae2fcc9914c` · [字段定义](../../DATASET.md)*
