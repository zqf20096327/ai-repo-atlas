# PNMnasa/ForFuture

⭐ 3 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/PNMnasa/ForFuture) · [官网](https://pnmnasa.github.io/ForFuture/) · 个人维护

**本地 LLM 驱动的 AI Vtuber 编程 ASMR 模拟器**

一个模拟 IDE 的桌面应用：两个本地 GGUF 模型实时结对编程，应用逐字打出它们生成的代码，同时播放机械键盘音效、模拟雨声/天气，并驱动 VTube Studio 虚拟形象。代码与聊天分别使用 qwen2.5-coder 与 qwen2.5 小型模型，可在 models/ 目录自行放置。VTube Studio 桥接、Context7 文档查询、浏览器搜索均为可选组件，缺失时自动降级。支持 Ctrl+R 软重启并保留已加载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个本地 GGUF 模型实时结对编程并逐字输出代码
- 机械键盘音效与雨声/天气模拟的 ASMR 场景
- VTube Studio 虚拟形象桥接（可选，离线时自动禁用）
- Ctrl+R 软重启：重建 UI 与线程但保留内存中的模型

## 适用场景

- 观看本地 AI 模型实时结对写代码的直播/录屏场景
- 搭配 VTube Studio 打造 AI Vtuber 编程内容
- 在本地小模型上实验代码生成与对话展示

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A fake IDE where two local LLMs pair-program in real time while the app types their code, plays mechanical-keyboard 
> L30: - code: `qwen2.5-coder-1.5b-instruct-q4_k_m.gguf`

## 星数曲线

```mermaid
xychart-beta
    title "PNMnasa/ForFuture 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2319628cc882` · [字段定义](../../DATASET.md)*
