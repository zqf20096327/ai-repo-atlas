# Shabich/Streamlet

⭐ 4 · Python · 推送 2026-12-14 · [GitHub](https://github.com/Shabich/Streamlet) · 个人维护

**检测网页选择题并让本地/在线 AI 实时给出提示与答案的浏览器扩展**

由浏览器扩展与本地 Python 服务器（serveur_qcm.py，端口 8765）组成：扩展读取激活标签页中的 QCM 题目与选项（单选按钮、复选框、ARIA 角色或页面文本），发送至服务器，由 Ollama 本地模型或 Claude 生成提示与答案，显示在页面右下角或弹窗中。README 声明其设计目的为对 AI 模型做真实条件下的 benchmark，并声明不对作弊类使用负责。提供分系统安装脚本、问答式配置、持久/临时两种服务器模式，支持 Chromium 浏览器与 Firefox 140+（签名 .xpi）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测页面 QCM 题目与选项并发送给 AI，实时显示提示与答案
- 三种引擎模式：仅 Claude、本地 Ollama + Claude 兜底、仅本地
- 本地模型可选 qwen3.5:4b / qwen3.5:2b 或任意 Ollama 模型
- 分平台安装脚本与持久/临时两种服务器运行模式

## 适用场景

- 在真实页面条件下对多个 AI 模型做答题 benchmark
- 本地 Ollama 模型离线生成选择题提示
- 通过弹窗切换 Claude Haiku/Sonnet/Opus 模型答题

## 场景标签

`模型评测` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Extension de navigateur qui lit la question de QCM affichée dans un onglet et demande à une IA
> L8:  (locale avec Ollama, ou en ligne avec Claude) un indice pour la trouver, et la réponse si tu le souhaites.
> L12: > **À lire avant d'utiliser Streamlet.** Cette application est avant tout conçue pour faire du **benchmark de

## 星数曲线

```mermaid
xychart-beta
    title "Shabich/Streamlet 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0fec0e645fd` · [字段定义](../../DATASET.md)*
