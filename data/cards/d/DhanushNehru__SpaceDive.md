# DhanushNehru/SpaceDive

⭐ 4 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/DhanushNehru/SpaceDive) · 个人维护

**macOS 本地模型桌面自动化助手：语音/文字指挥它点击输入**

在 Apple Silicon Mac 上本地运行的桌面自动化工具：用户语音或输入指令，模型读取前台窗口的可访问性信息（无截图），选择并执行点击、输入、打开应用等动作，循环直到完成。模型（Qwen3.5 4B，2.7 GB）经 llama.cpp 本地推理，仅监听 127.0.0.1，无需账号、API key 或云服务。内置安全机制：发送/删除/支付类按钮点击前须确认，不读取密码字段。限制：仅支持支持 Accessibility API 的应用，语音仅英文，需 macOS 14+、16 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 llama.cpp 推理，无账号/API key/云端依赖
- 通过 macOS Accessibility API 读取界面，小文本模型即可工作
- 代码级安全检查：敏感点击前确认，不触碰密码字段
- 支持 SPACEDIVE_MODEL 替换自定义 GGUF 模型

## 适用场景

- 语音口述让 Mac 自动打开应用、记笔记、搜索网页
- 无网络/隐私敏感环境下进行桌面操作自动化
- 辅助操作可访问性支持的应用界面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Tell your Mac what to do, out loud or in writing, and watch it do it. SpaceDive clicks, types and opens apps for you
> L57: 1. **Look:** read the front window's buttons, fields and text through the macOS Accessibility API. There are no scr
> L64: |Model|Qwen3.5 4B, 2.7 GB on disk, about 3.1 GB of memory while working|

## 星数曲线

```mermaid
xychart-beta
    title "DhanushNehru/SpaceDive 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8095e49d315d` · [字段定义](../../DATASET.md)*
