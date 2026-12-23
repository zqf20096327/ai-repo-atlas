# Fus3n/infinite-sides

⭐ 32 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Fus3n/infinite-sides) · 个人维护

**本地 LLM 驱动的 Infinite Craft 式元素合成桌面游戏**

用 PySide6 编写的 Infinite Craft 类游戏：玩家拖拽文字元素进行组合，由本地运行的 LLM（经 Ollama 调用，默认 llama2）生成合成结果，全部推理在本机完成，支持暗色模式。用户可在设置中自定义提示词、模型与 Ollama base URL，也可通过 ngrok 端口转发共享。安装方式包括 SourceForge 下载或 git clone 源码运行，需自备 Ollama 及至少一个模型，README 自述仍处开发阶段、功能不全且有 bug。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 拖拽组合元素，本地 LLM 生成合成结果
- 可自定义提示词、模型与 Ollama base URL
- 支持暗色模式与 ngrok 端口转发共享

## 适用场景

- 离线本地玩元素合成类游戏
- 自定义提示词做特定主题的合成玩法
- 通过端口转发与朋友共享本地游戏实例

## 场景标签

 · 领域:游戏/桌面应用

## 证据(README 行号)

> L3: Infinite Craft but in pyside6 and in your computer using local LLM with ollama and also has a dark mode.
> L22: Make sure you have ollama set up already and have atleast one model, currently infinite-sides uses llama2, all the 

## 星数曲线

```mermaid
xychart-beta
    title "Fus3n/infinite-sides 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-18 32 → 2026-12-23 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83dfa53ebe50` · [字段定义](../../DATASET.md)*
