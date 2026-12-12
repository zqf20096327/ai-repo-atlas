# FuJacob/cotabby

⭐ 1,152 · Swift · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/FuJacob/cotabby) · [官网](https://cotabby.app) · 个人维护

**为 macOS 全局文本框提供本地 AI 补全的菜单栏应用**

macOS 菜单栏应用，在几乎所有文本框中输出灰色的行内 ghost-text 补全，Tab 逐词接受；另提供 emoji 补全、行内宏（数学/单位/货币换算）、一键纠错。默认引擎为 Apple Intelligence 与本地开源 GGUF 模型（经 llama.cpp 在进程内运行），可选连接 OpenAI 兼容端点；无账号与遥测，密码等安全输入框自动拦截生成。要求 macOS 14+，AGPL v3 许可，由两名学生维护。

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

- 默认引擎在 Mac 本地运行，无账号与遥测
- 本地 GGUF 基座模型经 llama.cpp 进程内推理，支持自带任意 GGUF 模型
- 内置 4 档模型（约 0.8–5.0 GB），菜单栏内下载
- 行内宏、emoji 补全与一键纠错

## 适用场景

- 在任意应用输入时获得本地行内补全
- 不希望键入内容上传云端的写作场景
- 自建端点/Ollama 用户接入自有模型服务

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  Open-source, local-first AI autocomplete for macOS.
> L88: Under the hood, the Open Source engine runs local GGUF *base* models in-process through llama.cpp (via CotabbyInfer

## 星数曲线

```mermaid
xychart-beta
    title "FuJacob/cotabby 星数(近 21 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1109 --> 1159
    line [1113, 1114, 1113, 1115, 1118, 1123, 1125, 1126, 1127, 1128, 1130, 1131, 1132, 1134, 1137, 1140, 1144, 1145, 1148, 1155, 1153]
```

2026-11-13 1,113 → 2026-12-12 1,153（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c6af2c850987` · [字段定义](../../DATASET.md)*
