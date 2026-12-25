# R-Dilipkumar/rodeai

⭐ 3 · Kotlin · MIT · 推送 2026-12-23 · [GitHub](https://github.com/R-Dilipkumar/rodeai) · [官网](https://r-dilipkumar.github.io/rodeai.html) · 个人维护

**Android 本地 LLM agent：把成功操作自动固化为可复用工具**

一个 Android 应用，以本地 GGUF 模型作为“大脑”，从十个小动作（找应用、读 manifest、查数据、点击、输入等）组合出完成请求的步骤序列，验证有效后保存为新工具，工具以纯文本步骤和 JSON 存储，可编辑、停用或删除。支持 Shizuku 获取 shell 权限、录制操作生成工具、风险步骤执行前询问。安装方式为 Releases 页下载 APK；需要 Android 12+、arm64、约 8 GB 内存。项目自述处于早期状态，语音仅支持英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 从已验证成功的步骤自动生成可复用工具，工具以纯文本/JSON 存储
- 自带 GGUF 模型加载，支持 Qwen/Llama/Mistral/Phi/Gemma 等带 chat template 的模型
- 完全离线运行，无网络、无云、无账号、无需 root
- 命令先经 ShellPolicy 检查，工厂重置等操作永不执行，风险步骤需用户确认

## 适用场景

- 不写代码就让手机代为设置定时器、开关 Wi-Fi、给联系人发短信
- 在断网环境下用本地模型自动化手机操作
- 用 Shizuku 录制一遍手工操作，保存为可复用工具

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: It's the brain, Rodeai is the hands, and both live on your Android phone.
> L33: - 🛠️ **It makes its own tools.** It starts with ten small actions, like find an app, look inside it, open, look up,
> L138: - **What fits:** any GGUF chat model with its own chat template (Qwen, Llama, Mistral, Phi, Gemma…). Add the file 

## 星数曲线

```mermaid
xychart-beta
    title "R-Dilipkumar/rodeai 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `954609c5269c` · [字段定义](../../DATASET.md)*
