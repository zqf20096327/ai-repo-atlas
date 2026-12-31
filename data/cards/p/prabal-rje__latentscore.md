# prabal-rje/latentscore

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/prabal-rje/latentscore) · [官网](https://latentscore.com) · 个人维护

**本地无 GPU 从文本生成环境音乐的跨语言 SDK**

LatentScore 提供从文本提示生成平静环境音乐的开源程序化音频工具，支持 Python、TypeScript/JavaScript、Rust 四种形态及浏览器版本，无需 GPU 在本机运行。核心机制：文本经 LLM 蒸馏的检索模型映射到 14,035 个情绪标签的嵌入图谱，驱动程序化合成；带状态的 Score 引擎支持 steer() 平滑过渡，适用于随用户输入反应的编辑器、计时器、游戏等场景。Python 版在 Windows 上不支持原生安装，需经 Docker 或 Colab 运行。以 Apache 2.0 许可发布，并将呈现于 SIGGRAPH 2026 与 NIME 2026。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本生成环境音乐，本地 CPU 运行无需 GPU
- Python/TypeScript/Rust 三套 SDK 共享同一 spec 配置规范
- 带状态 Score 引擎支持幂等 steer() 与平滑 glide 过渡
- 浏览器版经 Pyodide 本地合成，Transformers.js 检索 14,035 个情绪

## 适用场景

- 为写作、专注计时等工具生成随输入变化的背景音乐
- 在浏览器中免安装试听并生成环境音景
- 在游戏中做反应式程序化配乐
- 在 Colab CPU 环境快速试跑渲染示例曲目

## 场景标签

 · 领域:生成式音频/创意工具

## 证据(README 行号)

> L7: LatentScore generates calm ambient music from text prompts on your own machine without a GPU. You can use it in Pyth
> L74: Open latentscore.com/demo to run the browser version directly. It synthesizes audio locally with Pyodide, searches 

## 星数曲线

```mermaid
xychart-beta
    title "prabal-rje/latentscore 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-12-02 45 → 2026-12-31 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `19377bd2fc0d` · [字段定义](../../DATASET.md)*
