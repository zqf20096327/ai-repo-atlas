# Drlinglong/Remis

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Drlinglong/Remis) · [官网](https://drlinglong.github.io/Remis/) · 个人维护 · 中文 README

**游戏 Mod 的 AI 本地化桌面工具：导入翻译并部署**

Windows 桌面应用（Tauri 2 + React + FastAPI + SQLite），将游戏 Mod 文件夹导入为本地项目进行 AI 翻译。内置术语表管理、变量与格式校验、Mod 更新后的增量翻译与记忆复用、并排校对与人审批准流程，一键生成可部署的本地化 Mod。支持 Victoria 3、Stellaris、EU4/5、HOI4、CK3、Surviving Mars 等 Paradox 格式，RimWorld 与 Project Zomboid 为预览支持。可接本地模型或云端提供商，另提供 localhost Agent API 供 Codex/Claude Code 等外部代理以审批门控方式操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目化本地化：导入 Mod、翻译、校对、增量更新、一键部署
- 增量翻译：仅重译变更行，复用已批准译文与翻译记忆
- Provider 灵活：支持本地 OpenAI 兼容运行时与多家云端 API
- localhost Agent API 与审批门控，外部代理可检查、规划、监控翻译

## 适用场景

- 把喜欢的 Mod 翻译成自己语言并在游戏中使用
- Mod 更新后只处理变更内容、保留已有译文
- 用术语表保持人名地名译名一致
- 让 AI 代理协助检查差异、规划批量翻译任务

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  Found a mod you love that isn’t available in your language? Import its folder into Remis to translate it.
> L112: |**Provider-flexible inference**|Use Gemini, OpenAI, Anthropic, DeepSeek, Grok, Qwen, NVIDIA NIM, Ollama, LM Studi
> L159: |**Desktop product engineering**|Tauri 2 + React 19 + FastAPI + SQLite, packaged together as a Windows desktop app

## 星数曲线

```mermaid
xychart-beta
    title "Drlinglong/Remis 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `db8f03121672` · [字段定义](../../DATASET.md)*
