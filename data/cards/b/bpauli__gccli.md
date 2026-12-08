# bpauli/gccli

⭐ 33 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bpauli/gccli) · 个人维护

**面向 Garmin 用户的终端 CLI，AI 助手可驱动**

用 Go 编写的 Garmin Connect 命令行客户端，覆盖活动下载/上传、健康数据、身体成分、训练、课程、设备、装备、目标、社交等接口，JSON/TSV 输出便于脚本化。凭据存于系统密钥环，token 自动刷新，429/5xx 重试。附带 SKILL.md 格式的 agent skill，使 Claude Code、Codex、Hermes、OpenClaw 等助手能用自然语言驱动 CLI，并支持 Garmin 中国域名。安装提供 Homebrew 与源码构建（Go 1.26+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 附带 SKILL.md agent skill，兼容 Claude Code/Codex/Hermes/OpenClaw
- JSON-first 输出，主版本内保持稳定，适合脚本与 agent 解析
- OAuth token 存于系统密钥环，自动刷新，支持 headless 与 MFA 登录
- 覆盖活动、健康、训练、设备、装备、社交等完整命令面

## 适用场景

- 在终端查询和下载 Garmin 活动（FIT/GPX/TCX）
- 让 AI 助手用自然语言记录训练、查询睡眠数据
- 管理多个 Garmin 账户与设备设置
- 自动化同步健康数据到自有脚本

## 场景标签

 · 领域:健康健身/开发者工具

## 证据(README 行号)

> L10: Fast, script-friendly CLI for Garmin Connect. Access activities, health data, body composition, workouts, courses, 
> L34: - **Agent-ready** - ships a bundled agent skill (`skills/gccli/`) that plugs into AI assistants like Claude Code, C
> L117: The skill uses the portable `SKILL.md` format (frontmatter + Markdown) and works with any agent runtime that suppo

## 星数曲线

```mermaid
xychart-beta
    title "bpauli/gccli 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-22", "2026-12-08"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-08 31 → 2026-12-08 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a64481f1f01f` · [字段定义](../../DATASET.md)*
