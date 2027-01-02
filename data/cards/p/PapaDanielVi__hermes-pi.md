# PapaDanielVi/hermes-pi

⭐ 11 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PapaDanielVi/hermes-pi) · [官网](https://github.com/PapaDanielVi/hermes-pi) · 个人维护

**把 Hermes AI agent 自托管到树莓派的 Telegram 私人助手部署方案**

面向 Raspberry Pi 4/5 的 Hermes Agent 一键部署仓库：通过交互式 install.sh（本地或 SSH 远程）安装 Docker 化的 Hermes，接入 Telegram 网关（双人 allowlist），内置免密钥 web_search/web_extract 与无头 Chromium 浏览器工具，按用户记忆以私有 GitHub 仓库备份（30 分钟 cron 同步），仅出站连接不开入站端口。语音模式默认启用，用 faster-whisper 本地转写与 Edge TTS 合成，无需 API key。可选 Claude Code 委托执行编码任务，另附只读安全检查脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 网关（allowlist）+ 语音气泡双向对话，faster-whisper 本地 STT 与 Edge TTS
- 免密钥 web_search/web_extract 与本地 Chromium，限流时回退 Playwright 服务
- 按用户记忆同步至私有 GitHub 仓库，30 分钟 cron + 关机前同步
- 交互式安装器支持本地或 SSH 远程部署，开机自启、断电可恢复

## 适用场景

- 在自家树莓派上运行只有自己可用的 Telegram AI 助手
- 不出内网端口、断电重启后仍在线的家庭服务器
- 在 Telegram 里让助手联网搜索并总结信息
- 通过 Telegram 委托 Claude Code 完成小段编码任务

## 场景标签

`AI 助手` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: Self-hosted Hermes Agent on Raspberry Pi 5 with:
> L22: Telegram ──► Hermes Gateway (Docker) ──► LLM (Anthropic / OpenRouter / Google Antigravity)
> L153: The installer enables voice mode by default. No API keys are needed: `scripts/04_hermes_start.sh` installs Hermes'

## 星数曲线

```mermaid
xychart-beta
    title "PapaDanielVi/hermes-pi 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-30 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a5de5fd34ac3` · [字段定义](../../DATASET.md)*
