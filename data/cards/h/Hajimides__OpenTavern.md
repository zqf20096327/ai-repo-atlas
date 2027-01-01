# Hajimides/OpenTavern

⭐ 15 · HTML · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Hajimides/OpenTavern) · [官网](https://opentavern.pages.dev) · 个人维护 · 中文 README

**单文件浏览器角色扮演聊天应用，兼容 SillyTavern 角色卡**

单个 HTML 文件的 AI 角色扮演聊天应用，浏览器打开即用，无需后端与安装。支持 SillyTavern V2/V3 角色卡导入导出、部分 World Info（世界书）、群聊与 @ 提及、自动+手动总结的记忆系统、独立总结 API、OPFS 本地存储。推理可走 OpenAI 兼容远程 API（预设 DeepSeek/智谱），也可切换 WebLLM 在浏览器本地推理（WebGPU，Llama-3.2 1B/3B）。许可为 PolyForm Noncommercial 1.0.0，非商业用途免费，商业用途需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件零配置运行，首次加载后可离线使用
- 兼容 SillyTavern V2/V3 角色卡与部分 World Info
- WebLLM 浏览器本地推理（WebGPU），主聊天无需 API Key
- 群聊与 @ 提及、分级卡片运行时（L0–L3）安全机制

## 适用场景

- 在浏览器中与多个 AI 角色进行角色扮演对话
- 导入并编辑 SillyTavern 格式角色卡与世界书
- 无后端环境下本地运行角色聊天（WebLLM + WebGPU）
- 多语言界面下的移动端角色聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: **OpenTavern** 是一个轻量、强大、单文件 AI 角色扮演聊天应用，兼容 SillyTavern V2/V3 角色卡与部分 World Info 能力，支持高级记忆系统和群聊功能。
> L30: - **浏览器本地推理（WebLLM，新功能）**：
> L221: - **Inference Backend** (New): Choose between **远程 API（OpenAI 兼容）** (default) or **浏览器本地 (WebLLM)**.

## 星数曲线

```mermaid
xychart-beta
    title "Hajimides/OpenTavern 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 15]
```

2026-12-23 10 → 2027-01-01 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fcc93f66dec2` · [字段定义](../../DATASET.md)*
