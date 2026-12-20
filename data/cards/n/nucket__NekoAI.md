# nucket/NekoAI

⭐ 30 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nucket/NekoAI) · [官网](https://nekoai.dev/) · 个人维护

**面向桌面用户的 AI 桌宠：陪伴、跟随光标并对话**

用 Tauri + Rust 构建的开源桌面宠物，继承经典 Neko/eSheep 形态：像素精灵在桌面游走、8 向跟随光标、气泡对话。AI 侧提供多 provider 接入（Gemini/Claude/OpenAI/NVIDIA NIM/Ollama 本地）、可调回复长度、SQLite 持久化用户记忆（可查看/删除）、随时间与空闲度变化的情绪引擎。隐私上无后端无遥测，API key 存入系统凭据库。跨平台分发安装包，源码构建需 Node.js/pnpm/Rust/Tauri CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider AI 对话：Gemini、Claude、OpenAI、NVIDIA NIM、本地 Ollama
- 持久化用户记忆存于 SQLite，可逐条查看或清除
- 零配置首次启动：自动检测本机 Ollama 实例并完成配置
- 情绪引擎每 60 秒依时间、空闲时长、活跃应用调整宠物状态与回复语气

## 适用场景

- 想要一个会在桌面游走并能对话的怀旧像素宠物
- 通过本地 Ollama 实现数据不出本机的桌面 AI 伙伴
- Windows/macOS/Linux 多平台使用同一款桌宠

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: NekoAI is an **open-source, AI-powered desktop pet** that lives on your screen. It wanders around your windows, rea
> L61: |🔌 Multi-provider AI (Claude, OpenAI, Gemini, NVIDIA NIM, Ollama local)|✅|

## 星数曲线

```mermaid
xychart-beta
    title "nucket/NekoAI 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-20"]
    y-axis "stars" 25 --> 31
    line [28, 26, 27, 29, 30, 30]
```

2026-11-21 28 → 2026-12-20 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1d7ac70de2f9` · [字段定义](../../DATASET.md)*
