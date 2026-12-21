# LorenzoSchavinski/unfold

⭐ 7 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/LorenzoSchavinski/unfold) · 个人维护

**Windows 全局悬停解释浮窗工具，内置离线本地模型或复用 Claude/Codex CLI**

面向 Windows 桌面的悬停解释工具：按住 Alt 悬停任意应用中的词语（经 UI Automation，OCR 兜底），生成 Crusader Kings 风格的可锁定嵌套解释卡片，可逐层展开；划选短语后 Ctrl+Shift+U 解释上下文，另有独立的 Ask Deeper 跟进聊天窗口。推理来源二选一：内置离线本地模型（一键下载 .gguf，Vulkan GPU+CPU 回退，30 分钟空闲自动卸载），或复用已登录的 claude/codex CLI，无需额外 API key。附 bionic reading、快速翻译、生词历史、明暗主题。便携版解压即用，或需 .NET 9 SDK 从源码构建。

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

- Alt 悬停任意 Windows 应用取词，Windows OCR 兜底
- 可锁定嵌套解释卡片，卡内下划线词可继续展开
- 内置离线本地模型：.gguf 下载、Vulkan GPU/CPU 回退、空闲自动卸载
- 复用已登录 claude/codex CLI，无需额外 API key

## 适用场景

- 在浏览器、PDF、IDE 里悬停查陌生术语的解释
- 阅读外文材料时划选短语做上下文解释与快速翻译
- 断网或不想付 API 费用时用内置本地模型离线工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: *Crusader Kings–style nested hover explanations for any Windows app — powered by a built-in offline Local AI or your
> L13: - **Built-in Local AI (offline)**: One-click download (`Fast ~1.1 GB`, `Balanced ~2.4 GB`, `Quality ~4.5 GB`, or cu

## 星数曲线

```mermaid
xychart-beta
    title "LorenzoSchavinski/unfold 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-21"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-10 6 → 2026-12-21 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d7986202c7bb` · [字段定义](../../DATASET.md)*
