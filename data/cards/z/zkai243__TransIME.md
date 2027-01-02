# zkai243/TransIME

⭐ 4 · C# · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zkai243/TransIME) · 个人维护 · 中文 README

**Windows 双向中英翻译输入法与全局划词工具，支持离线与云端模型**

面向 Windows 用户的双向中英翻译输入法与全局划词工具。输入法侧基于 TSF 集成 librime 与雾凇拼音词库，默认空格上屏中文、按 Tab 译英，另有英译中模式；划词功能提供语种判定、原地替换、ECDICT 词典与离线朗读。翻译引擎内置 CTranslate2 int8 量化离线 NMT 模型，免联网免 Key，同时可配置 Azure Translator、Ollama 与 OpenAI 兼容接口等云端引擎。采用 TSF 薄壳与后台进程双进程隔离，超时自动放行；架构图与 24 行代码段、9 行目录结构未完整展示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CTranslate2 int8 量化离线 NMT 模型，免联网免 Key
- 原生 TSF 系统输入法，集成 librime 1.18.0 与雾凇拼音词库
- 支持 Azure Translator、Ollama、OpenAI 兼容接口等云端引擎与 SSE 流式预览
- 全局划词翻译、ECDICT 词典、生词本与 CSV 导出

## 适用场景

- 在 Windows 上打中文拼音后一键译成英文上屏
- 阅读英文界面时划词翻译并原地替换
- 无网络或不想配置 API Key 的离线翻译输入场景

## 场景标签

 · 领域:输入法/翻译工具

## 证据(README 行号)

> L3:  Windows 原生双向中英翻译输入法 & 全局智能划词工具
> L65:  纯本地离线双向 NMT ：内置 CTranslate2 int8 量化模型，免联网免 Key，后台双方向静默预热，热推理仅 ~60 ms/句 。

## 星数曲线

```mermaid
xychart-beta
    title "zkai243/TransIME 星数(近 3 点)"
    x-axis ["2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bea54ab6bdb6` · [字段定义](../../DATASET.md)*
