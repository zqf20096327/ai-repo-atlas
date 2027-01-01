# cafali-com/itzam

⭐ 5 · Rust · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/cafali-com/itzam) · 个人维护

**本地 AI 语法润色桌面工具：任意应用中修正、改写与翻译文本**

跨平台桌面应用，在任何应用中选中文本后按快捷键调出菜单，执行修语法、精简、润色、翻译四类操作并逐词高亮改动，可用自定义 prompt 扩展。内置引擎通过 llama.cpp 在本机运行 GGUF 模型（默认 Gemma 4 E2B QAT），支持按应用/窗口标题设置语气 profile，模型闲置后自动卸载。也可接入 OpenAI 兼容 API 或 Ollama/LM Studio（默认关闭）。以安装包分发，macOS 需辅助功能权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级快捷键在任意应用中调用文本修正/改写/翻译
- 本地 llama.cpp 引擎运行 GGUF 模型，离线可用，无账号/遥测
- 4 个内置动作+自定义 prompt 动作与 Ask Itzam 一次性请求
- 支持 Ollama、LM Studio 与磁盘上已有 GGUF 文件复用

## 适用场景

- 聊天、邮件、浏览器中即时修正英文语法
- 无网络环境下润色与翻译文本
- 为不同应用配置不同的写作语气 profile
- 低配电脑上选用小模型做快速编辑

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  The fast, private, open-source Grammarly alternative.
> L31: 1. **Select text** in any app and click the small Itzam button, or press ⌘ Shift G ( Ctrl Shift G on Windows, Super
> L116: Already have GGUF files on disk? Itzam looks in the usual shared folders so you can skip a second download. It als

## 星数曲线

```mermaid
xychart-beta
    title "cafali-com/itzam 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-28 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ffed69365eff` · [字段定义](../../DATASET.md)*
