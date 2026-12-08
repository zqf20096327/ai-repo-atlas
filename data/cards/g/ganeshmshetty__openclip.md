# ganeshmshetty/openclip

⭐ 874 · Swift · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ganeshmshetty/openclip) · [官网](https://getopenclip.app) · 个人维护

**macOS 选中文本操作弹窗：脚本、AI 动作与扩展工作流**

Swift 编写的 macOS 文本操作工具：在任意应用中选中文本后弹出上下文操作栏，支持大小写转换、搜索、复制/剪切、数学表达式求值、运行 shell 脚本、触发快捷方式及查询 AI 模型。提供 ⌥⌘C 模糊搜索全部动作的搜索面板，扩展以 JavaScript/Shell/AppleScript/URL scheme 形式写入 ~/.openclip/extensions/ 目录，并有内置扩展商店。AI 动作为可选项，可调用本地 Ollama 模型、Apple Intelligence 或 OpenAI/Anthropic API key，执行全部在本地进行，无遥测。要求 macOS 14+。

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

- 任意应用中选中文本即弹出上下文操作栏
- 扩展支持 JavaScript、Shell、AppleScript、URL scheme 四种形式
- 可选 AI 动作：本地 Ollama、Apple Intelligence 或 OpenAI/Anthropic
- ⌥⌘C 模糊搜索动作目录，零遥测全本地执行

## 适用场景

- 选中文字后一键转换大小写、查词典或搜索
- 对选中文本运行自定义脚本与快捷指令
- 用本地模型对选中文本做摘要、改写等 AI 处理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Select text in any app, and OpenClip pops up with contextual actions — transform text, run shell scripts, trigger s
> L36: - **Optional AI actions**: Run text through local Ollama models, Apple Intelligence, or OpenAI/Anthropic keys.

## 星数曲线

```mermaid
xychart-beta
    title "ganeshmshetty/openclip 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 731 --> 877
    line [743, 755, 759, 761, 762, 765, 771, 799, 803, 808, 815, 818, 821, 822, 828, 833, 834, 840, 842, 844, 846, 849, 855, 865, 865]
```

2026-11-08 743 → 2026-12-08 865（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `20d9b605592f` · [字段定义](../../DATASET.md)*
