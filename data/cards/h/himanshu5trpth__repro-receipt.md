# himanshu5trpth/repro-receipt

⭐ 8 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/himanshu5trpth/repro-receipt) · 个人维护

**给科研实验记录可验证溯源凭证的 CLI 与 agent 技能**

一个实验与构建运行的溯源记录工具：用户提供显式命令及声明的输入/输出/随机种子，工具记录 git 状态、Python 与包版本、硬件描述符，并以流式 SHA-256 生成输入输出摘要写入 repro-receipt.json；后续可用 --rerun 与 rtol/atol 容差复跑验证，支持 diff 两份凭证、导出屏蔽密钥的 .zip 验证包及离线 HTML 凭证。核心引擎需 Python 3.10+，零第三方运行时依赖，同时以 SKILL.md 形式接入 Claude、Antigravity、ChatGPT/Codex 等宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录 git SHA、环境锁、脱敏命令与 SHA-256 输入输出摘要
- --rerun 复跑验证支持 9 种判定（含容差判定 VERIFIED_WITHIN_TOLERANCE）
- repro bundle 导出屏蔽 .env/.pem/密钥类文件的验证包
- 以 SKILL.md 形式支持 Claude/Antigravity/Codex/Cursor 宿主

## 适用场景

- 给论文、消融实验和基准表附上可验证的复现凭证
- 合并代码前检查数据集篡改、脏工作树与环境漂移
- 审稿人或学生用一条命令复现报告中的指标
- 在 GitHub Actions 中自动验证实验结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Repro Receipt (`repro` in the terminal, `/repro` in supported hosts) acts as a skeptical lab notary for experiments 
> L78: 1. **Provenance and secret redaction (`provenance.py`).** Before running your command, Repro Receipt reads the curr
> L34: |Claude|`skills/repro/SKILL.md` with `.claude-plugin/plugin.json`|`/repro-receipt:repro` where plugin skills are su

## 星数曲线

```mermaid
xychart-beta
    title "himanshu5trpth/repro-receipt 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-07 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8e1f31d6fe24` · [字段定义](../../DATASET.md)*
