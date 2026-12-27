# GLFzr/QianBi-Novel

⭐ 54 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/GLFzr/QianBi-Novel) · [官网](https://github.com/GLFzr/QianBi-Novel/releases/latest) · 个人维护 · 中文 README

**给网文作者的长篇 AI 共写桌面应用：设定不崩、引证可验**

面向中文网文作者的 Windows 桌面应用（PySide6+QML），以流水线方式组织长篇 AI 共写：条目化世界书按预算注入设定、正则 must 契约做确定性复检并拦截违规锁定、三层审校（本地 L0 预检 + 6 维 LLM 终审 + 引证验真与三票投票）、剧情反哺回写世界书。提供自动档与六阶段共写档两种模式，BYOK 全本地存储，内置 10 套题材预设，支持通过安装包、便携包或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 正则 must 契约注入每张正文 prompt 并零成本确定性复检
- 三层审校：L0 确定性预检、引证验真 + k=3 投票降噪
- Ollama/llama.cpp/LM Studio/vLLM 等本地模型一键接入，免 Key
- 条目化世界书按锚点与预算注入，含 dropped 留痕

## 适用场景

- 长篇网文写到数百章时保持设定与伏笔一致
- 同人创作导入外部设定集并逐条验真落盘
- 用本地模型免 Key 写作且数据不出本机

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: **人 AI 共写的长篇网文创作台** —— AI 全程透明写作，人永远是作者。
> L46: - 🏠 **本地模型（v0.20.4）**：Ollama / llama.cpp / LM Studio / vLLM / KoboldCpp / text-gen-webui 一键接入——免 Key、可扫描本机端口，写作走 Op
> L81: 系统要求：Windows 10/11 x64。无需安装 Python。

## 星数曲线

```mermaid
xychart-beta
    title "GLFzr/QianBi-Novel 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 50 --> 56
    line [51, 52, 54, 55, 54, 55, 54, 54]
```

2026-11-28 51 → 2026-12-27 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `154ae50605e6` · [字段定义](../../DATASET.md)*
