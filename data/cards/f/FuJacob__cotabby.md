# FuJacob/cotabby

⭐ 1,173 · Swift · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/FuJacob/cotabby) · [官网](https://cotabby.app) · 个人维护

**macOS 全局本地 AI 自动补全输入工具，无需联网**

面向 macOS 用户的本地优先输入补全工具：在几乎所有文本框中跟随光标显示灰色建议，Tab 逐词接受，另支持 emoji 补全、内联宏（数学/单位/汇率换算）、一键纠错。三种引擎可选：Apple Intelligence（macOS 26+）、内置下载的开源 GGUF 模型（经 llama.cpp 进程内推理）、以及可自行配置的 OpenAI 兼容端点。默认引擎全部本地运行，无账号与遥测；密码等安全字段中禁用生成。以 dmg 安装包与 Homebrew cask 分发，AGPL v3 许可，由两名学生维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在任意 macOS 文本框内联 ghost-text 补全，Tab 逐词接受
- 内置 4 档 GGUF 模型（0.8–5 GB）经 llama.cpp 本地推理，支持自带任意 GGUF 模型
- 可选 OpenAI 兼容端点（含本地 Ollama），凭据存于 Keychain
- 无遥测/分析/崩溃上报，安全字段中阻止生成

## 适用场景

- 日常写作时在任意应用中获得本地自动补全
- 不希望键盘输入内容离开本机的隐私场景
- 用内联宏快速做数学、单位与货币换算
- 通过自建 Ollama 端点接入自己的模型

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L31: Cotabby adds AI autocomplete to almost any text field on your Mac. As you type, a gray suggestion appears inline ne
> L88: Under the hood, the Open Source engine runs local GGUF *base* models in-process through llama.cpp (via CotabbyInfer

## 星数曲线

```mermaid
xychart-beta
    title "FuJacob/cotabby 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1128 --> 1177
    line [1132, 1134, 1137, 1140, 1144, 1145, 1148, 1155, 1153, 1152, 1157, 1160, 1161, 1163, 1162, 1163, 1164, 1166, 1167, 1168, 1173, 1173]
```

2026-12-02 1,132 → 2026-12-31 1,173（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4040e842a311` · [字段定义](../../DATASET.md)*
