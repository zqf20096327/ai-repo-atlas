# ganeshmshetty/openclip

⭐ 968 · Swift · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ganeshmshetty/openclip) · [官网](https://getopenclip.app) · 个人维护

**macOS 选中文本动作弹窗，可运行脚本与 AI 动作**

面向 macOS 用户的文本操作工具：在任意应用中选中文本后弹出上下文动作栏，支持大小写转换、搜索、复制剪切、数学表达式求值，以及通过 JavaScript/Shell/AppleScript/URL scheme 编写的自定义扩展；扩展以文件夹形式存放于 ~/.openclip/extensions/，并可从内置 Extension Store 安装社区扩展。AI 动作标注为可选，可调用本地 Ollama 模型、Apple Intelligence 或 OpenAI/Anthropic key。以 Swift 6 编写，声称零遥测、本地执行。通过 Homebrew cask、dmg 安装包或源码构建获取，源码构建需 macOS 14+、Xcode 与 XcodeGen。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中文本后即时弹出上下文动作栏
- JavaScript/Shell/AppleScript/URL scheme 四种扩展方式
- 可选 AI 动作：本地 Ollama、Apple Intelligence、OpenAI/Anthropic
- ⌥⌘C 热键模糊搜索全部动作目录

## 适用场景

- 在任意 macOS 应用中快速转换、复制、搜索选中文本
- 为常用文本操作编写自定义脚本扩展
- 选中文本后调用本地大模型进行处理

## 场景标签

 · 领域:效率工具/桌面应用

## 证据(README 行号)

> L16: Select text in any app, and OpenClip pops up with contextual actions — transform text, run shell scripts, trigger s
> L36: - **Optional AI actions**: Run text through local Ollama models, Apple Intelligence, or OpenAI/Anthropic keys.

## 星数曲线

```mermaid
xychart-beta
    title "ganeshmshetty/openclip 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 834 --> 980
    line [846, 849, 855, 865, 874, 890, 904, 908, 909, 913, 919, 923, 925, 927, 932, 936, 938, 943, 946, 953, 956, 958, 961, 964, 968, 968]
```

2026-12-04 846 → 2027-01-02 968（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d9ec7a33e28e` · [字段定义](../../DATASET.md)*
